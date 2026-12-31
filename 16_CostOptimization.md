# Centralized AWS Resource Tagging Across Multiple Accounts

**AWS Services:** AWS Resource Explorer, AWS Resource Groups & Tag Editor, AWS Lambda, IAM, Boto3, AWS Organizations

**Learning Resources:**
- [AWS Resource Explorer – YouTube Tutorial](https://www.youtube.com/watch?v=3kBW8Rb8Cno)
- [Master AWS with Python and Boto3 – Udemy](https://www.udemy.com/course/master-aws-with-python-and-boto3/?couponCode=MT261228G1)

---

## Interview Question 1: Centralized Resource Tagging & Cost Optimization

**Scenario:**

AWS monthly utilization cost has increased by 40%. The environment contains 500+ EC2 instances, Amazon RDS databases, and other AWS resources across multiple regions. Many resources do not have proper tagging.

**How would you implement a centralized tagging solution to improve cost visibility, resource ownership, and cost optimization?**

### Solution / Implementation

### Step 1: Enable AWS Resource Explorer

AWS Resource Explorer helps discover and search supported AWS resources across multiple regions.

**Console Procedure:**

1. Log in to AWS Management Console.
2. Search for **AWS Resource Explorer**.
3. Navigate to Settings.
4. Enable Resource Explorer in all required AWS Regions.
5. Select `us-east-1` as the aggregator Region.
6. Enable cross-Region search.
7. Navigate to Views.
8. Select Create view.
9. View name: `AllResources`
10. Leave resource filters empty to include all resources supported by Resource Explorer.
11. Save the view.
12. Select the view and configure it as the default view.

**Benefits:**
- Centralized resource discovery across regions.
- Identify resource ownership.
- Search resources using existing tags.
- Maintain a centralized resource inventory.

**Important:** Resource Explorer is a resource discovery service. It does not directly identify expensive, idle, or underutilized resources.

### Step 2: Identify Existing and Missing Tags

Use the following tagging standards:

| Tag Key | Example Value |
|---|---|
| Division | IT |
| Environment | Production |
| Owner | Bryan |
| SupportTeam | linuxOps |
| AppName | Informatica |
| CostCenter | CC1001 |

**Approach:**

1. Use Resource Explorer to discover supported resources.
2. Export or retrieve resource ARNs.
3. Use AWS Resource Groups & Tag Editor to inspect and manage tags.
4. Use Python Boto3 and Resource Groups Tagging API to automate tagging.
5. Identify resources with missing or incorrect tag values.
6. Generate a report before applying changes.

**Note:** Resource Explorer searches and Tag Editor do not guarantee discovery of every untagged resource. Supplement the inventory with AWS Config, service-specific APIs, or other inventory mechanisms where necessary.

### Step 3: Automate Tagging Using Python and Boto3

Two implementation options:

**Option A – Existing Python scripts**

- [Lambda_Resource_Explore.py](https://github.com/RekhuGopal/PythonHacks/blob/main/AWS_Tagging_ResourceExplorer_Tageditor/Lambda_Resource_Explore.py) – Adapt for AWS Lambda.
- [Resource_Explore.py](https://github.com/RekhuGopal/PythonHacks/blob/main/AWS_Tagging_ResourceExplorer_Tageditor/Resource_Explore.py) – Execute locally.
- https://github.com/Avinash-Mahto/resource_tagging 

**Option B – Custom Python automation**

Use the following Python script to:
- Discover resources using AWS Resource Explorer.
- Read existing resource tags.
- Infer Environment, Owner, SupportTeam and AppName from the Name tag.
- Check EC2 and RDS instance states.
- Generate missing or incorrect tag updates.
- Run in dry-run mode before making actual changes.

### Step 4: Python Automation Script

**Filename:** `aws_auto_tagging.py`

```python
"""
AWS Resource Explorer name-based tagging.
Dry-run by default.

Run locally:
python aws_auto_tagging.py

Lambda handler:
aws_auto_tagging.lambda_handler

Set DRY_RUN=false only after reviewing logs and permissions.
"""

import json
import os
import re
from collections import defaultdict

import boto3

VIEW_ARN = os.getenv(
    "VIEW_ARN",
    "arn:aws:resource-explorer-2:us-west-2:357171621133:view/all-resources/2a87ad65-7bf3-4be5-984f-864c935e6a3b",
)

SEARCH_REGION = VIEW_ARN.split(":")[3]

DRY_RUN = os.getenv("DRY_RUN", "true").lower() != "false"

OWNERS = {
    "Production": ("Bryan", "linuxOps"),
    "Development": ("Keyon", "devOps"),
    "Testing": ("Murali", "testOps"),
    "Staging": ("Arun", "stageOps"),
    "PreProduction": ("Arun", "stageOps"),
}

APPS = {
    "jeb": "Jebronics",
    "inf": "Informatica",
    "del": "Deloite",
}


def infer_tags(name):

    text = name.casefold()
    compact = re.sub(r"[-_\s]+", "", text)

    if "preprod" in compact:
        env = "PreProduction"

    else:
        candidates = [
            v for k, v in (
                ("prod", "Production"),
                ("dev", "Development"),
                ("test", "Testing"),
                ("stage", "Staging")
            ) if k in text
        ]

        env = candidates[0] if len(candidates) == 1 else "Unknown"

    apps = [
        value for key, value in APPS.items()
        if key in text
    ]

    app = apps[0] if len(apps) == 1 else "Unknown"

    tags = {"Division": "IT"}

    if env in OWNERS:
        owner, team = OWNERS[env]

        tags.update(
            Environment=env,
            Owner=owner,
            SupportTeam=team
        )

    if app != "Unknown":
        tags["AppName"] = app

    return tags


def discover():

    client = boto3.client(
        "resource-explorer-2",
        region_name=SEARCH_REGION
    )

    arns = set()

    for page in client.get_paginator("search").paginate(
        QueryString="tag.key:Name",
        ViewArn=VIEW_ARN
    ):

        if page.get("Count", {}).get("Complete") is False:
            raise RuntimeError(
                "More than 1,000 search matches: "
                "partition queries by Region or resource type "
                "before tagging."
            )

        arns.update(
            item["Arn"]
            for item in page.get("Resources", [])
        )

    return sorted(arns)


def current_schedule(arn, region, cache):

    """Current state, NOT a start/stop policy."""

    parts = arn.split(":", 5)

    if len(parts) < 6:
        return "Unknown"

    service, resource = parts[2], parts[5]

    try:

        if service == "ec2" and re.fullmatch(
            r"instance/i-[a-zA-Z0-9]+", resource
        ):

            ec2 = cache.setdefault(
                (region, "ec2"),
                boto3.client("ec2", region_name=region)
            )

            instance_id = resource.split("/")[-1]

            result = ec2.describe_instances(
                InstanceIds=[instance_id]
            )

            state = result["Reservations"][0]["Instances"][0]["State"]["Name"]

            return {
                "running": "Running",
                "stopped": "Stopped"
            }.get(state, "Unknown")

        if service == "rds" and resource.startswith("db:"):

            rds = cache.setdefault(
                (region, "rds"),
                boto3.client("rds", region_name=region)
            )

            status = rds.describe_db_instances(
                DBInstanceIdentifier=resource[3:]
            )["DBInstances"][0]["DBInstanceStatus"]

            return {
                "available": "Running",
                "stopped": "Stopped"
            }.get(status, "Unknown")

    except Exception as exc:

        print(f"State lookup failed for {arn}: {exc}")

    return "Unknown"


def execute(dry_run=True):

    grouped = defaultdict(list)

    for arn in discover():

        parts = arn.split(":", 5)

        if len(parts) < 6 or not parts[3]:
            print("Skipping global or invalid ARN:", arn)
            continue

        grouped[parts[3]].append(arn)

    stats = {
        "reviewed": 0,
        "planned": 0,
        "updated": 0,
        "failed": 0,
        "not_returned": 0
    }

    cache = {}

    for region, arns in grouped.items():

        client = boto3.client(
            "resourcegroupstaggingapi",
            region_name=region
        )

        for offset in range(0, len(arns), 20):

            batch = arns[offset:offset + 20]

            try:

                response = client.get_resources(
                    ResourceARNList=batch
                )

            except Exception as exc:

                stats["failed"] += len(batch)

                print(
                    f"Cannot read tags in {region}: {exc}"
                )

                continue

            mappings = response.get(
                "ResourceTagMappingList", []
            )

            stats["not_returned"] += (
                len(batch) - len(mappings)
            )

            for item in mappings:

                arn = item["ResourceARN"]

                existing = {
                    tag["Key"]: tag["Value"]
                    for tag in item.get("Tags", [])
                }

                name = existing.get("Name", "")

                if not name:
                    continue

                stats["reviewed"] += 1

                expected = infer_tags(name)

                schedule = current_schedule(
                    arn, region, cache
                )

                if schedule != "Unknown":
                    expected["Schedule"] = schedule

                # Unrecognized values are skipped,
                # not tagged as Unknown.

                changes = {
                    key: value
                    for key, value in expected.items()
                    if existing.get(key) != value
                }

                if not changes:
                    continue

                stats["planned"] += 1

                print(
                    json.dumps({
                        "Name": name,
                        "ARN": arn,
                        "Changes": changes,
                        "DryRun": dry_run
                    })
                )

                if dry_run:
                    continue

                try:

                    result = client.tag_resources(
                        ResourceARNList=[arn],
                        Tags=changes
                    )

                    if result.get("FailedResourcesMap"):

                        stats["failed"] += 1

                        print(
                            "Tagging failed:",
                            result["FailedResourcesMap"]
                        )

                    else:

                        stats["updated"] += 1

                except Exception as exc:

                    stats["failed"] += 1

                    print(
                        f"Tagging failed for {arn}: {exc}"
                    )

    print("Summary:", json.dumps(stats))

    return stats


def lambda_handler(event, context):

    try:

        return {
            "statusCode": 200,
            "body": json.dumps(execute(DRY_RUN))
        }

    except Exception as exc:

        print("Execution failed:", str(exc))

        return {
            "statusCode": 500,
            "body": json.dumps({
                "error": str(exc)
            })
        }


if __name__ == "__main__":

    execute(DRY_RUN)
```

### Step 5: Execute and Validate

**Local execution:**

1. Install Python and Boto3.
2. Configure AWS credentials using an IAM user or IAM role.
3. Configure the Resource Explorer View ARN.
4. Execute the Python script.

```bash
pip install boto3

export VIEW_ARN="arn:aws:resource-explorer-2:REGION:ACCOUNT_ID:view/VIEW_NAME/VIEW_ID"

python aws_auto_tagging.py
```

**Expected output (example):**

```json
{
  "Name": "prod-inf-web01",
  "ARN": "arn:aws:ec2:us-east-1:123456789012:instance/i-1234567890",
  "Changes": {
    "Division": "IT",
    "Environment": "Production",
    "Owner": "Bryan",
    "SupportTeam": "linuxOps",
    "AppName": "Informatica",
    "Schedule": "Running"
  },
  "DryRun": true
}
```

Review the output and validate the proposed tag values.

Once validated, configure:

```bash
export DRY_RUN=false

python aws_auto_tagging.py
```

### Step 6: Automate Through AWS Lambda

Instead of executing the Python script manually, deploy it through AWS Lambda.

**Implementation:**

1. Create an IAM execution role for Lambda.
2. Attach the required permissions:
   - Resource Explorer search permissions.
   - Resource Groups Tagging API read/write permissions.
   - EC2 DescribeInstances.
   - RDS DescribeDBInstances.
   - CloudWatch Logs permissions.
3. Package the Python script with Boto3 if required by the deployment environment.
4. Create Lambda function `AWS-Auto-Tagging`.
5. Configure environment variables:
   - `VIEW_ARN`
   - `DRY_RUN=true`
6. Configure the handler:

```text
aws_auto_tagging.lambda_handler
```

7. Execute a test invocation.
8. Review CloudWatch Logs.
9. Validate proposed tag changes.
10. Change `DRY_RUN` to `false` after approval.
11. Schedule execution through Amazon EventBridge.

**For multiple AWS accounts:**

Use AWS Organizations and a centralized automation account.

- Create a cross-account IAM role in member accounts.
- Allow the central Lambda execution role to assume the member-account role.
- Use STS AssumeRole to obtain temporary credentials.
- Execute discovery and tagging in each account.
- Aggregate tagging reports centrally.

---

## Step 7: Enforce Tagging Standards Going Forward

Implement preventive and detective controls to avoid the same problem recurring.

| AWS Service | Purpose |
|---|---|
| AWS Organizations | Centralized multi-account governance |
| AWS Tag Policies | Define standardized tag keys and allowed values |
| AWS Config | Detect resources with missing or non-compliant tags |
| AWS Lambda | Automatically remediate approved tagging violations |
| EventBridge | Trigger automation based on scheduled or resource events |
| Cost Explorer | Analyze cost by tag |
| AWS Budgets | Monitor spending and configure alerts |
| Compute Optimizer | Identify EC2 and other supported resource optimization opportunities |

**Important:** Activate the required cost allocation tags in AWS Billing before using them for cost analysis. Tag policies standardize tags but do not automatically tag every resource.

---

## Important Technical Considerations

1. The provided Python script searches for `tag.key:Name`. Therefore, resources without a Name tag will not be discovered by this particular search query.
2. Resource Groups Tagging API supports only resources and services integrated with the API. Use service-specific APIs or AWS Config for additional coverage.
3. The script currently operates against one AWS account's credentials. Multi-account support requires STS AssumeRole and cross-account IAM configuration.
4. Name-based tagging is a heuristic. Validate the naming convention before applying changes.
5. The `Schedule` tag in this example represents the current EC2/RDS state, not an actual scheduling policy. Avoid using runtime state as a permanent resource tag.
6. The sample ARN, account ID, region, owner mapping and application mapping must be replaced with actual environment values.
7. Use dry-run mode, CloudWatch logging and approval before enabling automatic tagging.
8. For production deployment, implement pagination, retries, throttling handling and Lambda execution-time controls.

---

## Interview Follow-up: How Does This Solution Reduce AWS Cost?

**Answer:**

Tagging itself does not directly reduce AWS cost. It provides resource ownership and cost visibility, allowing us to identify which application, team or environment is consuming resources.

After implementing tagging:

1. Activate cost allocation tags in AWS Billing.
2. Use Cost Explorer to analyze spending by Environment, Owner, AppName and CostCenter.
3. Identify idle EC2 instances and unattached EBS volumes.
4. Identify underutilized EC2 and RDS instances.
5. Use AWS Compute Optimizer for right-sizing recommendations.
6. Use scheduled start/stop automation for eligible non-production workloads.
7. Review S3 storage classes and lifecycle policies.
8. Configure AWS Budgets and EventBridge alerts.

**Expected outcome:** Better cost accountability, improved resource governance, identification of idle resources and measurable reduction in unnecessary AWS expenditure.

---

## Quick Interview Summary

**Question:** How would you implement centralized tagging across 500+ AWS resources?

**Answer:**

I would enable AWS Resource Explorer for cross-region resource discovery, establish a standard tagging policy, and use Python Boto3 with Resource Groups Tagging API to automate the identification and remediation of missing or incorrect tags.

For automation, I would deploy the script through AWS Lambda and use EventBridge for scheduled execution. For multiple AWS accounts, I would use AWS Organizations and cross-account IAM roles with STS AssumeRole.

Finally, I would activate cost allocation tags, integrate Cost Explorer and AWS Budgets, and use AWS Config to continuously monitor tagging compliance.

## Scenario: Centralized AWS Governance & Cost Optimization Across 100 AWS Accounts

**Question:**

Your organization has 100 AWS accounts across multiple projects and environments. Management wants centralized governance, mandatory tagging, security restrictions, and account-wise cost reporting. How would you implement this?

### Interview-Ready Answer

I would use **AWS Organizations** as the central management platform.

**Implementation Steps:**

1. **Create AWS Organization:** Create an organization with All Features enabled.

2. **Create Organizational Units (OUs):** Organize AWS accounts based on projects and environments, such as Production, Development, Testing, Security, and Shared Services.

3. **Onboard Existing Accounts:** Invite existing AWS accounts into the organization and move them into their respective OUs.

4. **Configure SCPs:** Apply Service Control Policies to restrict unauthorized activities, such as disabling CloudTrail, using unapproved AWS Regions, and deleting critical production resources.

5. **Configure IAM Identity Center (SSO):** Implement centralized user authentication and role-based access across all member accounts.

6. **Implement Tag Policies:** Define standardized resource tags such as Project, Environment, Owner, CostCenter, and ManagedBy.

7. **Enforce Resource Tagging:** Use Terraform default tags, CloudFormation, and AWS Config to apply and monitor tagging compliance.

8. **Enable Consolidated Billing:** Use AWS Organizations consolidated billing to view all member-account spending centrally from the Management Account.

9. **Activate Cost Allocation Tags:** Activate resource-level cost allocation tags and AWS account tags for project-wise and account-wise cost tracking.

10. **Configure Cost Monitoring:** Use AWS Cost Explorer, Cost Categories, AWS Budgets, and Cost Anomaly Detection to monitor spending and identify unexpected cost increases.

11. **Implement Cost Optimization:** Review resource utilization and implement rightsizing, automated scheduling, and Savings Plans where appropriate.

### Expected Outcome

- Centralized management of all AWS accounts.
- Consistent security policies and governance.
- Standardized resource tagging and ownership.
- Account-wise and project-wise cost visibility.
- Reduced unnecessary AWS spending.
- Improved security, compliance, and operational efficiency.

**Key services to remember:**

`Resource Explorer → Boto3 → Lambda → EventBridge → AWS Config → Cost Explorer → AWS Budgets`

