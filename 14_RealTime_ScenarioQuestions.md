# AWS Experienced Cloud Engineer 

**Target Role:** Senior AWS Cloud Engineer / AWS Infrastructure Engineer / AWS SysOps Administrator

**Experience Level:** 5–10+ Years

**Focus Areas:** EC2, VPC, IAM, AWS Systems Manager, EC2 Image Builder, Terraform, CloudFormation, Patching, Troubleshooting, Security and Cost Optimization.

---
# Infosys – AWS Interview Questions

1. **Mass EC2 Provisioning Across Multiple AWS Regions:**  
   How would you automate the provisioning of 500 EC2 instances across five AWS Regions, using five different AMIs (100 instances per AMI)? Each AMI requires different post-installation configurations and scripts. How would you ensure the correct scripts execute during instance provisioning?

2. **AWS Systems Manager – Multi-OS Patching:**  
   How would you use AWS Systems Manager (SSM) to patch 400+ EC2 instances running Windows, Red Hat, Ubuntu, and Amazon Linux across Production, Development, Testing, and Staging environments?

3. **Golden AMI Creation, Multi-Region Distribution & Mass EC2 Deployment:**  
   How would you design an end-to-end automated solution using AWS-native services to create customized Golden AMIs, validate and approve them, distribute them across five AWS Regions, and deploy 500 EC2 instances (100 per Region)?

   **Follow-up Questions:**
   - How would you identify whether an EC2 instance belongs to Production or Development if it has no tags or naming convention?
   - Can AWS Organizations Tag Policies automatically prevent EC2 instance creation when mandatory tags are missing?
   - What happens if an EC2 instance is tagged correctly but its attached EBS volumes are not tagged?
   - How would you automatically tag resources created manually through the AWS Management Console instead of Terraform?
   - How would you allocate the cost of shared infrastructure, such as NAT Gateways, Transit Gateway, shared ALBs, and centralized logging, across multiple environments?

4. **EC2 Connectivity Troubleshooting:**  
   An application user is unable to connect to an EC2 instance. Security Groups, subnet route tables, and Network ACL inbound and outbound rules appear to be configured correctly. How would you investigate and identify the root cause?

5. **EC2 Crash During EBS Volume Attachment:**  
   A DBA is attaching multiple EBS volumes to a production EC2 instance, and the instance unexpectedly crashes and becomes unresponsive. As an IaaS Administrator, how would you investigate the incident, identify the root cause, and restore the instance while minimizing production downtime?

6. **EC2 Instance Type Modification:**  
   When you change the instance type of an existing EC2 instance, what happens in the background? Explain the process and its impact.

7. **Infrastructure Security Tools:**  
   What security tools do you use to secure your cloud infrastructure? Have you worked with AWS Inspector, Lacework, or Vanta? What are their purposes?

8. **Public IP vs Elastic IP:**  
   What is the difference between a Public IP address and an Elastic IP address in AWS?

9. **Troubleshooting an OS-Crashed EC2 Instance:**  
   How would you troubleshoot and recover an EC2 instance when its operating system crashes and the instance becomes inaccessible?

10. **AWS Cost Increase & Centralized Resource Tagging:**  
    AWS monthly infrastructure costs have increased by 40%. The environment contains 500+ EC2 instances, RDS databases, and other AWS resources across multiple Regions, with many resources missing proper tags. How would you implement a centralized tagging solution to improve cost visibility, resource ownership, and cost optimization?

# 1. Provision 500 EC2 Instances Across 5 AWS Regions Using Different AMIs and Post-Installation Scripts

### Interview Question

Your organization needs to provision 500 EC2 instances across five different AWS Regions, with 100 instances in each Region.

Each Region must use a different Golden AMI. Additionally, each AMI requires different post-installation configurations and application-specific scripts.

How would you automate the entire provisioning process while ensuring that the correct AMI and corresponding post-installation script are executed in each Region?

### Solution – Option 1: Terraform + AWS Services

Use Terraform to provision the infrastructure across multiple AWS Regions.

**Step 1: Configure Multiple AWS Providers**

Define five AWS provider configurations using aliases.

```hcl
provider "aws" {
  region = "us-east-1"
  alias  = "use1"
}

provider "aws" {
  region = "us-west-1"
  alias  = "usw1"
}

provider "aws" {
  region = "us-west-2"
  alias  = "usw2"
}

provider "aws" {
  region = "eu-west-1"
  alias  = "euw1"
}

provider "aws" {
  region = "ap-south-1"
  alias  = "aps1"
}
```

**Step 2: Define Region-Specific AMIs and Configurations**

Maintain a mapping of:

- AWS Region.
- AMI ID.
- Instance count.
- Instance type.
- Post-installation script.

Example:

| Region | AMI | Count | Post-installation |
|---|---|---:|---|
| us-east-1 | AMI-Prod-01 | 100 | Install Apache |
| us-west-1 | AMI-Prod-02 | 100 | Install Nginx |
| us-west-2 | AMI-Prod-03 | 100 | Install Docker |
| eu-west-1 | AMI-Prod-04 | 100 | Install Java |
| ap-south-1 | AMI-Prod-05 | 100 | Install Monitoring Agent |

**Step 3: Create Reusable Terraform Modules**

Create a reusable EC2 module containing:

- AMI ID
- Instance type
- Instance count
- Subnet ID
- Security group
- IAM instance profile
- User Data

Call the module separately for each Region using the appropriate provider alias.

**Step 4: Execute Region-Specific User Data**

Use EC2 User Data to execute the corresponding post-installation script.

Example:

```bash
#!/bin/bash
yum install -y httpd
systemctl enable --now httpd
```

Use different scripts for each Region.

**Step 5: Execute Terraform**

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

**Step 6: Validate Deployment**

- Verify 100 EC2 instances in each Region.
- Confirm the correct AMI is used.
- Check User Data execution logs.
- Verify application services.
- Use AWS Systems Manager to validate instance health and configuration.

### Solution – Option 2: AWS Native Services

Use CloudFormation StackSets, EC2 Launch Templates and Auto Scaling Groups.

**Step 1:** Create five different EC2 Launch Templates, each containing the respective AMI, instance type, security groups and User Data.

**Step 2:** Create five Auto Scaling Groups.

Configure each ASG with:

```text
Desired Capacity: 100
Minimum Capacity: 100
Maximum Capacity: 100
```

**Step 3:** Use CloudFormation StackSets to deploy the infrastructure across the five Regions.

**Step 4:** Attach the respective Launch Template to each ASG.

**Step 5:** Execute the appropriate post-installation script using User Data.

**Step 6:** Use AWS Systems Manager to validate the installation and manage the instances.

**Step 7:** Monitor deployment using CloudWatch.

### Important Interview Points

- Terraform provider aliases help manage multiple AWS Regions.
- Terraform modules provide reusable infrastructure code.
- AMI IDs are Region-specific. Copy AMIs to the target Regions before deployment if necessary.
- User Data generally executes during the initial instance launch, not on every reboot by default.
- Auto Scaling Groups maintain the desired instance count, but can replace unhealthy instances.
- For strict one-time deployment of exactly 100 instances, consider Terraform `count` or another controlled provisioning mechanism instead of relying on ASG behavior.
- Use SSM Run Command for post-deployment configuration and validation when more control is required.

---

### Solution – Option 3: AWS EC2 Image Builder + AWS Native Services

Use **EC2 Image Builder** to automate Golden AMI creation, application installation, configuration and distribution across multiple AWS Regions.

Use **Launch Templates + Auto Scaling Groups** to provision 100 EC2 instances in each Region.

### Architecture

```text
                 AWS EC2 Image Builder
                          |
             Create 5 Golden AMI Pipelines
                          |
          +---------------+---------------+
          |               |               |
       AMI-01           AMI-02          AMI-03 ...
      Apache            Nginx           Docker
          |               |               |
      Distribute      Distribute       Distribute
      to Region 1     to Region 2      to Region 3
          |               |               |
      Launch           Launch           Launch
      Template         Template         Template
          |               |               |
        ASG              ASG             ASG
       100 EC2          100 EC2         100 EC2

              Repeat for all 5 Regions
                   Total: 500 EC2
```

### Step 1: Create IAM Roles for EC2 Image Builder

Create the required IAM roles and permissions.

**Image Builder service role:**
- Allow EC2 Image Builder to create and manage image-building resources.
- Attach the appropriate EC2 Image Builder managed policy, such as `EC2InstanceProfileForImageBuilder`.
- Configure the trust relationship for the EC2 Image Builder service.

**Image Builder instance profile:**
- Create an instance profile for the temporary EC2 instance used during image creation.
- Attach `AmazonSSMManagedInstanceCore` if Systems Manager connectivity is required.
- Configure the appropriate instance profile in the Image Builder infrastructure configuration.

Ensure the service role and build-instance profile are configured separately with the required permissions.

### Step 2: Create Region-Specific Image Builder Components

Navigate to:

`EC2 Console → EC2 Image Builder → Components → Create component`

Create five components with different application installation and configuration scripts.

| Component | Region | Installation / Configuration |
|---|---|---|
| dev-app-01 | us-east-1 | Install Apache |
| dev-app-02 | us-west-1 | Install Nginx |
| dev-app-03 | us-west-2 | Install Docker |
| dev-app-04 | eu-west-1 | Install Java |
| dev-app-05 | ap-south-1 | Install Monitoring Agent |

Example component build script for Apache:

```yaml
name: install-apache
description: Install and enable Apache web server
schemaVersion: 1.0

phases:
  - name: build
    steps:
      - name: InstallApache
        action: ExecuteBash
        inputs:
          commands:
            - dnf install -y httpd
            - systemctl enable httpd
            - echo "Apache installed by Image Builder" > /var/www/html/index.html

  - name: validate
    steps:
      - name: VerifyApache
        action: ExecuteBash
        inputs:
          commands:
            - rpm -q httpd
```

Create corresponding components for Nginx, Docker, Java and the monitoring agent.

*Note: Adjust installation commands according to the selected base operating system.*

### Step 3: Create Five Image Recipes

Navigate to:

`EC2 Image Builder → Image recipes → Create image recipe`

Create five separate recipes.

Each recipe should contain:

- Base operating system AMI.
- Required application component.
- Additional configuration components, if needed.
- Appropriate recipe version.

Example:

| Image Recipe | Base AMI | Component |
|---|---|---|
| recipe-app-01 | RHEL / Amazon Linux | Apache |
| recipe-app-02 | RHEL / Amazon Linux | Nginx |
| recipe-app-03 | RHEL / Amazon Linux | Docker |
| recipe-app-04 | RHEL / Amazon Linux | Java |
| recipe-app-05 | RHEL / Amazon Linux | Monitoring Agent |

### Step 4: Configure Image Builder Infrastructure and Distribution

For each pipeline:

**Infrastructure configuration**
- Select the build instance type.
- Configure the build VPC, subnet and security groups.
- Associate the Image Builder instance profile.
- Configure logging if required.

**Distribution configuration**
- Specify the target AWS Region.
- Configure the AMI name and description.
- Configure cross-Region AMI distribution where required.
- Configure launch permissions and encryption settings, if applicable.

Important: AMI IDs are Region-specific. If an AMI is built in one Region and distributed to another, Image Builder creates a regional copy with a different AMI ID.

### Step 5: Create and Execute Five Image Builder Pipelines

Navigate to:

`EC2 Image Builder → Image pipelines → Create image pipeline`

Create five pipelines and associate each with its respective:

- Image recipe.
- Infrastructure configuration.
- Distribution configuration.

Execute the pipelines.

Image Builder automatically:

1. Launches a temporary build EC2 instance.
2. Applies the selected components.
3. Installs the required application and configurations.
4. Runs validation and image tests.
5. Creates the Golden AMI.
6. Distributes the AMI to the configured target Region.
7. Terminates temporary build resources after completion.

### Step 6: Create Region-Specific Launch Templates

After the Golden AMIs are available, create five Launch Templates.

| Region | Golden AMI | Launch Template |
|---|---|---|
| us-east-1 | AMI-Prod-01 | LT-App-01 |
| us-west-1 | AMI-Prod-02 | LT-App-02 |
| us-west-2 | AMI-Prod-03 | LT-App-03 |
| eu-west-1 | AMI-Prod-04 | LT-App-04 |
| ap-south-1 | AMI-Prod-05 | LT-App-05 |

Configure each Launch Template with:

- Correct regional AMI ID.
- Instance type.
- Security groups.
- Key pair, if required.
- IAM instance profile.
- EBS volume configuration.
- User Data, only for additional runtime configuration if required.

### Step 7: Create Five Auto Scaling Groups

Create one Auto Scaling Group per Region and associate it with the corresponding Launch Template.

Configure each ASG:

```text
Desired Capacity: 100
Minimum Capacity: 100
Maximum Capacity: 100
```

Ensure the selected subnets and Availability Zones are appropriate for the workload.

The ASG will launch 100 instances using the respective Golden AMI and maintain the desired capacity by replacing unhealthy instances.

### Step 8: Automate Deployment Across All Five Regions

Use AWS CloudFormation StackSets or Terraform to deploy the five regional Launch Templates and Auto Scaling Groups.

Maintain a configuration mapping of:

- Region.
- Golden AMI ID.
- Launch Template.
- Instance type.
- Desired instance count.
- Subnet and security group details.

This avoids manually creating 500 instances individually.

### Step 9: Validate and Monitor

Use AWS Systems Manager and CloudWatch to validate the deployment.

**Validation:**
- Confirm 100 EC2 instances in each Region.
- Verify the correct AMI ID.
- Check instance status and Systems Manager connectivity.
- Verify the required application services.
- Review Image Builder build and test logs.

**Monitoring:**
- CloudWatch EC2 metrics.
- Auto Scaling Group health.
- CloudWatch alarms.
- SNS notifications for deployment failures.

---

### Important Interview Points

1. EC2 Image Builder automates Golden AMI creation, testing, versioning and distribution.
2. Image Builder components define application installation and configuration steps.
3. Image recipes combine a base image with the required components.
4. Image Builder pipelines automate the complete image creation workflow.
5. AMI IDs are Region-specific; cross-Region distribution creates regional AMI copies.
6. Launch Templates define the AMI and EC2 launch configuration.
7. Auto Scaling Groups maintain the desired instance capacity and replace unhealthy instances.
8. CloudFormation StackSets support multi-Region infrastructure deployment.
9. Systems Manager helps manage and validate the deployed EC2 instances.
10. For application configurations that must happen after launch, use SSM State Manager, Run Command or User Data as appropriate.

### Real-Time Design Consideration

**What if the application installation script changes?**

Update the corresponding Image Builder component version, update the image recipe and execute the pipeline to create a new Golden AMI.

After validating the new AMI, update the relevant regional Launch Template to a new version and roll out the new instances using an Auto Scaling Instance Refresh or another controlled replacement strategy.

This provides a repeatable and version-controlled Golden AMI lifecycle without manually configuring hundreds of EC2 instances.

# 2. Have You Worked With AWS Systems Manager? Explain Its Components and Real-Time Usage.

### Interview Question

Have you worked with AWS Systems Manager? Explain how you use it to centrally manage, troubleshoot and automate thousands of EC2 instances across multiple AWS accounts and Regions.

### Answer

AWS Systems Manager is an AWS-native operational management service used to manage EC2 instances, on-premises servers and supported hybrid environments centrally.

### Important Systems Manager Components

| Component | Purpose |
|---|---|
| Fleet Manager | Centrally manage and inspect instances |
| Session Manager | Secure shell access without SSH/RDP inbound access |
| Run Command | Execute commands on multiple instances |
| Automation | Automate operational workflows |
| Patch Manager | Automate OS and security patching |
| State Manager | Maintain desired instance configurations |
| Parameter Store | Centrally store configuration parameters and secrets |
| Inventory | Collect OS, software and instance inventory |
| Maintenance Windows | Schedule operational activities |
| Distributor | Distribute software packages |

### Real-Time Scenario 1: Application Team Needs EC2 Access

**Problem:** Application team needs to access an EC2 instance, but the organization does not want to expose SSH port 22 publicly.

**Solution:**

1. Attach an IAM instance profile with `AmazonSSMManagedInstanceCore` to the EC2 instance.
2. Ensure SSM Agent is installed and running.
3. Ensure the instance can communicate with Systems Manager endpoints through HTTPS port 443.
4. Configure IAM permissions for the application team.
5. Open Systems Manager → Session Manager.
6. Select the EC2 instance.
7. Start a session.

**Benefits:**

- No public SSH access required.
- No need to distribute SSH private keys.
- Centralized access control through IAM.
- Session logging can be configured.

### Real-Time Scenario 2: Execute Commands on 500 EC2 Instances

**Problem:** A Linux administrator needs to check disk utilization across 500 EC2 instances.

**Solution:**

1. Open Systems Manager → Run Command.
2. Select `AWS-RunShellScript`.
3. Select the target instances using tags or resource groups.
4. Enter the command:

```bash
df -h
free -m
uptime
```

5. Execute the command.
6. Review command execution results.
7. Export or store output in S3 or CloudWatch Logs where configured.

### Real-Time Scenario 3: Automate Operational Activities

Use Systems Manager Automation Documents to automate:

- EC2 stop/start.
- AMI creation.
- EBS snapshot creation.
- Instance troubleshooting.
- Maintenance operations.
- Resource cleanup.

**Key Difference:**

- Run Command: Executes commands on managed instances.
- Automation: Orchestrates multi-step operational workflows.
- State Manager: Maintains the desired configuration continuously.

---

# 3. Design an End-to-End Golden AMI Automation and Multi-Region EC2 Deployment Solution

### Interview Question

Your organization needs to deploy 500 EC2 instances across five AWS Regions. Each Region requires 100 instances built from a different Golden AMI.

Each Golden AMI must undergo customized installation and configuration activities before it is approved for production deployment.

How would you design an end-to-end automated solution using AWS-native services?

### Proposed Architecture

```text
AWS EC2 Image Builder
        |
        v
Custom Build Components
        |
        v
Image Recipes
        |
        v
Image Pipelines
        |
        v
Golden AMI Creation
        |
        v
AMI Testing and Validation
        |
        v
Multi-Region AMI Distribution
        |
        v
EC2 Launch Templates
        |
        v
Auto Scaling Groups / EC2 Deployment
        |
        v
AWS Systems Manager
        |
        v
CloudWatch Monitoring
```

### Step 1: Create Custom Build Components

Use EC2 Image Builder to create OS-specific installation and configuration components.

Examples:

- Install Apache or Nginx.
- Install Docker.
- Install application dependencies.
- Configure monitoring agents.
- Apply security hardening.
- Configure OS parameters.

### Step 2: Create Image Recipes

Create separate image recipes for different application requirements.

Each recipe contains:

- Base AMI.
- OS version.
- Build components.
- Component versions.
- Additional configuration.

### Step 3: Create Infrastructure Configuration

Configure:

- IAM instance profile.
- Instance type.
- VPC and subnet.
- Security group.
- Key pair, if required.
- Logging destination.

### Step 4: Create Image Pipelines

Create separate pipelines for the different Golden AMIs.

Configure the pipeline to execute manually or on a schedule.

### Step 5: Execute and Validate Golden AMIs

Run the pipelines.

Monitor:

- Build instance creation.
- Component execution.
- Image testing.
- AMI creation.
- Build instance termination.

Do not approve an AMI for production until the validation process succeeds.

### Step 6: Distribute AMIs Across Regions

Use EC2 Image Builder distribution settings to distribute the approved AMIs to the required AWS Regions.

If AMIs are encrypted, ensure the necessary KMS key permissions and regional key configuration are available.

### Step 7: Deploy EC2 Instances

Use Terraform or CloudFormation with region-specific AMI mappings.

Deploy 100 instances per Region with the appropriate launch configuration.

### Step 8: Validate and Monitor

Use:

- Systems Manager for configuration validation.
- CloudWatch for monitoring.
- EventBridge for pipeline and deployment event automation.
- SNS for notifications.

### Follow-up Question 1: How Would You Identify Whether an EC2 Instance Belongs to Production or Development if It Has No Tags and No Naming Convention?

**Answer:**

There is no reliable way to determine the environment purely from the EC2 instance itself if no identifying metadata or naming convention exists.

I would investigate:

1. Check the subnet and VPC association.
2. Check attached security groups.
3. Review attached IAM instance profiles.
4. Check application configuration and deployment records.
5. Review CloudTrail for the instance creation event and associated deployment identity.
6. Check CMDB or application ownership records.
7. Consult the application owner before assigning the environment.

**Important:** Network placement and security groups provide clues, not definitive proof. I would not automatically tag an instance as Production or Development based only on these clues.

### Follow-up Question 2: Can AWS Organizations Tag Policies Automatically Reject EC2 Creation When Mandatory Tags Are Missing?

**Answer:**

No. AWS Organizations Tag Policies primarily enforce standardized tag keys, capitalization and allowed values for supported resource types.

They do not universally prevent resource creation when mandatory tags are missing.

**Solution:**

Use the following:

1. Implement SCPs where supported service actions and request conditions allow mandatory request-tag enforcement.
2. Use IAM policies with `aws:RequestTag` and `aws:TagKeys` conditions.
3. Configure tag-on-create for supported resources.
4. Use AWS Config to detect missing mandatory tags.
5. Use EventBridge and Lambda for remediation.

**Example IAM condition:**

```json
{
  "Effect": "Deny",
  "Action": "ec2:RunInstances",
  "Resource": "*",
  "Condition": {
    "Null": {
      "aws:RequestTag/Environment": "true"
    }
  }
}
```

This is an illustrative policy condition. A production policy must account for the resource types and authorization behavior of `RunInstances`, including required tags on associated resources.

### Follow-up Question 3: What Happens If an EC2 Instance Is Tagged Correctly but Its Attached EBS Volumes Are Not Tagged?

**Answer:**

EC2 instance tags are not automatically inherited by attached EBS volumes.

As a result:

- EC2 costs may be allocated correctly.
- EBS storage costs may not be allocated correctly.
- Cost reporting by Environment or Application may be incomplete.

**Solution:**

1. Enable tag specifications for EBS volumes in the EC2 Launch Template.
2. Configure volume tagging during EC2 provisioning.
3. Use `ec2:CreateTags` permissions.
4. Implement EventBridge and Lambda for additional tagging automation.
5. Use AWS Config to detect non-compliant EBS volumes.

**Important:** Use EC2 Launch Template TagSpecifications to tag both instances and their EBS volumes during provisioning.

### Follow-up Question 4: How Would You Automatically Tag Resources Created Manually Through AWS Console Instead of Terraform?

**Answer:**

Terraform is not mandatory for tagging automation. I would use AWS-native services based on whether resources already exist or are newly created.

**1. Bulk Tagging Existing Resources – Resource Groups & Tag Editor**

1. Open **AWS Console → Resource Groups & Tag Editor**.
2. Select the required Regions and resource types.
3. Search and select multiple resources.
4. Choose **Manage tags of selected resources**.
5. Add or update the required tags and save.

**Example:**

```text
Environment = Production
Owner       = Infrastructure
CostCenter  = CC1001
Application = WebApp
```

**2. Automatically Tagging Newly Created Resources – EventBridge + Lambda**

1. EventBridge captures supported resource creation events.
2. Lambda extracts the resource ID, account, Region and metadata.
3. Determine tag values using approved mappings or CMDB information.
4. Apply tags using service-specific APIs or Resource Groups Tagging API.
5. CloudWatch monitors and logs the automation.
6. AWS Config detects resources with missing or non-compliant tags.

**3. AWS Services – Quick Reference**

| Requirement | AWS Service |
|---|---|
| Bulk-tag existing resources | Resource Groups & Tag Editor |
| Automatic tagging of new resources | EventBridge + Lambda |
| Standardize tag keys and values | AWS Organizations Tag Policies |
| Detect missing or non-compliant tags | AWS Config |
| Cost visibility | Cost Explorer + Cost Allocation Tags |

**Important Interview Points:**

- Tag Editor is primarily used for bulk tagging existing resources.
- EventBridge + Lambda automates tagging of newly created resources.
- Tag Policies standardize tags but do not universally block resource creation when tags are missing.
- Not all AWS services support the same tagging APIs or creation events; some require service-specific automation or scheduled compliance checks.

### Follow-up Question 5: How Would You Allocate Costs of Shared Infrastructure Across Multiple Environments?

**Scenario:**

Your organization has shared resources:

- NAT Gateways.
- Transit Gateway.
- Shared Application Load Balancers.
- Centralized logging.
- Shared networking infrastructure.

These resources are used by Production, Development and Testing environments.

**Answer:**

I would implement a centralized cost allocation strategy.

**Step 1: Identify Shared Infrastructure**

Create an inventory of shared resources and their monthly costs.

**Step 2: Establish Allocation Rules**

Example:

| Environment | Allocation Percentage |
|---|---:|
| Production | 60% |
| Development | 25% |
| Testing | 15% |

**Step 3: Collect Usage Metrics**

Use:

- VPC Flow Logs.
- Transit Gateway metrics.
- CloudWatch metrics.
- Load Balancer access logs.
- Service-specific usage metrics.

**Step 4: Calculate Cost Allocation**

For example, if the monthly NAT Gateway cost is $1,000:

- Production: $600.
- Development: $250.
- Testing: $150.

**Step 5: Implement Cost Reporting**

Use:

- AWS Cost Explorer.
- Cost and Usage Reports (CUR) or AWS Data Exports.
- Amazon S3.
- Athena.
- QuickSight.

**Important:** Shared resource costs may require usage-based allocation instead of fixed percentages. For example, allocate NAT Gateway processing charges based on bytes processed by each environment, where reliable attribution is available.

---

# 4. EC2 Connectivity Issue – Security Groups, NACLs and Routes Look Good

### Interview Question

An application user reports that they cannot connect to an EC2 instance.

You have checked the following:

- Security Group inbound and outbound rules.
- Subnet route table.
- Network ACL inbound and outbound rules.

Everything appears correct.

How would you investigate the connectivity issue?

### Step-by-Step Troubleshooting

**Step 1: Understand the Connectivity Problem**

Clarify:

- Is the user connecting through SSH, RDP or an application port?
- Is the connection timing out or getting connection refused?
- Is the issue affecting one user or multiple users?
- Is the issue intermittent or permanent?

**Step 2: Verify EC2 Instance Status**

Check:

- Instance state.
- System status checks.
- Instance status checks.
- Boot and system logs.

If the instance is unhealthy, investigate the OS before proceeding.

**Step 3: Verify IP Connectivity**

Check:

- Public IP or private IP.
- Elastic IP association.
- Correct destination IP.
- DNS resolution.
- Source IP from the client side.

Example:

```bash
ping <EC2-IP>
traceroute <EC2-IP>
nslookup <EC2-DNS>
```

Note: Ping may be blocked by ICMP rules, so a failed ping does not automatically indicate a connectivity failure.

**Step 4: Check OS Firewall**

Linux:

```bash
systemctl status firewalld
iptables -L -n
nft list ruleset
```

Windows:

```powershell
Get-NetFirewallProfile
Get-NetFirewallRule
```

**Step 5: Verify the Application Service**

Linux:

```bash
systemctl status sshd
ss -tulnp
netstat -tulnp
```

Check whether the required service is listening on the expected port.

Example:

```bash
ss -tulnp | grep 22
```

**Step 6: Check Network Interface**

```bash
ip addr
ip route
ip -s link
```

Check for:

- Incorrect IP configuration.
- Interface down.
- Routing problems.
- Packet drops.

**Step 7: Check VPC-Level Connectivity**

Investigate:

- VPC peering.
- Transit Gateway attachments.
- VPN or Direct Connect.
- Route propagation.
- Overlapping CIDR blocks.
- NAT Gateway or Internet Gateway.
- Source/destination check, if routing through an EC2 NAT instance or network appliance.

**Step 8: Use AWS Diagnostic Tools**

- VPC Reachability Analyzer.
- VPC Flow Logs.
- EC2 Serial Console, if supported and enabled.
- Systems Manager Session Manager.
- CloudWatch.

**Step 9: Identify the Root Cause and Resolve**

Examples:

| Observation | Possible Root Cause |
|---|---|
| Connection timeout | Network path or firewall issue |
| Connection refused | Service not listening or actively rejecting |
| SSH port closed | sshd service stopped |
| DNS resolution failure | DNS or Route 53 configuration |
| Localhost works, remote access fails | OS firewall or interface binding |
| Only one subnet affected | Route table or subnet-specific configuration |

**Interview Tip:** Do not immediately modify security groups. Troubleshoot from the client to the EC2 network interface and finally to the OS and application layer.

---

# 5. EC2 Instance Crashed While Attaching Multiple EBS Volumes

### Interview Question

A DBA is attaching multiple EBS volumes to a production EC2 instance. During this activity, the EC2 instance unexpectedly crashes and becomes unresponsive.

As an IaaS Administrator, how would you investigate the incident, identify the root cause and restore the instance while minimizing production downtime?

### Step-by-Step Investigation

**Step 1: Check EC2 Instance Status**

Open EC2 → Instances.

Verify:

- Instance state.
- System status checks.
- Instance status checks.
- Recent state transition events.

Identify whether the instance is:

- Running but unreachable.
- Stopped.
- Rebooting.
- Terminated.

**Step 2: Check CloudWatch Metrics**

Review:

- CPUUtilization.
- NetworkIn / NetworkOut.
- EBSReadBytes / EBSWriteBytes.
- EBSIOBalance% where applicable.
- EBS throughput and IOPS metrics.
- Instance-level EBS performance metrics.

Check for unusual activity during the incident.

**Step 3: Investigate EC2 and EBS Configuration**

Verify:

1. Number of attached EBS volumes.
2. Instance type EBS attachment limits.
3. Volume type and size.
4. Provisioned IOPS and throughput.
5. Availability Zone compatibility.
6. EBS volume attachment state.
7. NVMe device mapping where applicable.

**Step 4: Check OS Logs**

If the instance is accessible through SSM or the EC2 Serial Console:

```bash
dmesg -T
journalctl -xb
journalctl -k
```

Check:

- Kernel panic.
- Out-of-memory events.
- I/O errors.
- Filesystem errors.
- Device discovery failures.
- Multipath or storage driver issues.

**Step 5: Investigate Mount and Filesystem Configuration**

Check:

```bash
lsblk
blkid
df -h
mount
cat /etc/fstab
```

Possible causes:

- Incorrect filesystem UUID.
- Invalid `/etc/fstab` entry.
- Duplicate mount configuration.
- Incorrect device mapping.
- Filesystem corruption.
- Mount timeout during boot.

**Step 6: Check EBS Attachment Limits**

Verify the EC2 instance type's supported EBS attachment limit.

Some instance families have different EBS attachment limits and NVMe behavior.

Do not assume that attaching more volumes is automatically supported.

### Recovery Procedure

**Scenario A: Instance Is Running but OS Is Unresponsive**

1. Try Systems Manager Session Manager.
2. Review system logs and metrics.
3. Use EC2 Serial Console if available.
4. If required, perform a controlled reboot after assessing the impact.

**Scenario B: Instance Fails to Boot**

1. Stop the affected EC2 instance if required.
2. Take snapshots of the affected EBS volumes before making changes.
3. Detach the root volume if necessary.
4. Attach the root volume to a healthy recovery EC2 instance in the same Availability Zone.
5. Inspect filesystem and boot configuration.
6. Correct invalid `/etc/fstab` entries or filesystem issues.
7. Reattach the root volume to the original instance.
8. Start the instance and validate boot.

**Scenario C: Root Volume or Data Corruption**

1. Identify the affected volume.
2. Restore from a known-good EBS snapshot if necessary.
3. Attach the restored volume.
4. Validate filesystem integrity and application data.
5. Coordinate database recovery with the DBA.

### Root Cause Possibilities

| Symptom | Possible Cause |
|---|---|
| Instance becomes unresponsive | I/O saturation or kernel issue |
| Instance fails during boot | Invalid fstab entry |
| Device not detected | Driver or device mapping issue |
| I/O errors | EBS or filesystem problem |
| Out-of-memory | Memory pressure during workload |
| Attachment failure | EBS attachment limit or configuration issue |

**Interview Tip:** Never immediately detach production volumes or reboot the instance without assessing the impact. Preserve snapshots and coordinate with the DBA before storage-level recovery.

---

# 6. How Would You Manage OS Patching and Configuration Across Thousands of EC2 Instances?

### Interview Question

Your organization has thousands of EC2 instances running different operating systems, including:

- Amazon Linux.
- Red Hat Enterprise Linux.
- Ubuntu.
- Windows Server.

How would you implement centralized patch management and configuration management across all these instances?

### Solution: AWS Systems Manager

Use AWS Systems Manager Patch Manager, State Manager and Maintenance Windows.

### Step 1: Prepare EC2 Instances

Ensure:

- SSM Agent is installed and running.
- EC2 instance profile has required Systems Manager permissions.
- Instances can access Systems Manager endpoints over HTTPS port 443.
- Required package repositories are reachable.
- Instances are registered as Systems Manager managed nodes.

For on-premises or non-AWS servers, configure Systems Manager hybrid activation.

### Step 2: Group Instances

Create logical groups using tags.

Example:

| Environment | Patch Group |
|---|---|
| Production Linux | PatchGroup-Prod-Linux |
| Development Linux | PatchGroup-Dev-Linux |
| Production Windows | PatchGroup-Prod-Windows |
| Development Windows | PatchGroup-Dev-Windows |

### Step 3: Configure Patch Baselines

Create appropriate patch baselines for:

- Amazon Linux.
- RHEL.
- Ubuntu.
- Windows Server.

Define:

- Approved patches.
- Rejected patches.
- Security classification.
- Criticality.
- Approval delay.

Use separate baselines where different OS versions or environments require different patch policies.

### Step 4: Configure Maintenance Windows

Schedule patching according to business requirements.

Example:

| Environment | Schedule |
|---|---|
| Development | First Saturday |
| Testing | Second Saturday |
| Production | Third Saturday |

### Step 5: Perform Patch Scanning

Initially execute a scan-only operation.

Review:

- Missing security patches.
- Critical patches.
- Reboot requirements.
- Failed patch installations.

### Step 6: Apply Patches

Use Systems Manager Patch Manager to execute:

```text
Scan
   |
   v
Review Missing Patches
   |
   v
Approval
   |
   v
Install Patches
   |
   v
Reboot if Required
   |
   v
Post-Patch Validation
```

### Step 7: Monitor and Report

Use:

- Systems Manager Compliance.
- Systems Manager Inventory.
- CloudWatch.
- S3 for reports.
- SNS for notifications.

### Step 8: Implement Configuration Management

Use Systems Manager State Manager or Ansible to maintain:

- Required packages.
- Services.
- Configuration files.
- Security settings.
- Monitoring agents.

**Important:** Patch Manager handles OS patching, while State Manager helps maintain desired configuration. They solve related but different problems.

---

# 7. How Would You Automate OS and Security Patching Using AWS Systems Manager Patch Manager?

### Interview Question

Your organization manages multiple environments containing more than 1,000 EC2 instances, on-premises servers and supported edge infrastructure.

The infrastructure runs multiple Linux distributions and Windows versions.

How would you establish a uniform, automated patching process using AWS Systems Manager?

### Supported Environments

- EC2 instances running supported operating systems.
- On-premises servers.
- VMs running in other cloud providers.
- Supported hybrid and edge infrastructure.

**Important:** Systems Manager hybrid activations support eligible non-AWS servers, but macOS is not supported as a Systems Manager hybrid managed node.

### Prerequisites

1. SSM Agent installed and running.
2. IAM instance profile or hybrid activation with required permissions.
3. Managed node registered with Systems Manager.
4. Outbound HTTPS connectivity to required Systems Manager endpoints.
5. Access to OS package repositories.
6. Appropriate OS and patch baseline support.

### Step 1: Verify Managed Nodes

Open:

```text
AWS Systems Manager
    → Fleet Manager
    → Managed Nodes
```

Verify all required EC2 instances and hybrid nodes are registered.

### Step 2: Configure Patch Baselines

Navigate to:

```text
Systems Manager
    → Patch Manager
    → Patch baselines
```

Create or use appropriate patch baselines.

Example:

```text
PatchBaseline-Prod-RHEL
PatchBaseline-Dev-RHEL
PatchBaseline-Prod-Windows
PatchBaseline-Dev-Windows
```

Configure patch approval rules according to security and operational requirements.

### Step 3: Associate Patch Groups

Assign instances to patch groups using tags.

Example:

```text
PatchGroup = Prod-RHEL
PatchGroup = Dev-RHEL
PatchGroup = Prod-Windows
```

Associate the corresponding patch baseline with each patch group.

### Step 4: Configure Maintenance Windows

Navigate to:

```text
Systems Manager
    → Maintenance Windows
    → Create maintenance window
```

Define:

- Schedule.
- Duration.
- Cut-off time.
- Target instances.
- Registered tasks.

### Step 5: Configure Patching Tasks

Register a Run Command task using:

```text
AWS-RunPatchBaseline
```

Use the appropriate operation:

**Scan only:**

```json
{
  "Operation": "Scan"
}
```

**Scan and Install:**

```json
{
  "Operation": "Install"
}
```

### Step 6: Execute Patching

Execute the maintenance window.

Monitor:

- Execution status.
- Missing patches.
- Installation failures.
- Reboot status.
- Compliance results.

### Step 7: Validate After Patching

Linux:

```bash
uname -r
rpm -qa --last
systemctl --failed
```

Ubuntu:

```bash
uname -r
apt list --upgradable
systemctl --failed
```

Windows PowerShell:

```powershell
Get-HotFix
Get-Service
```

### Step 8: Generate Reports

Use Systems Manager Compliance and Inventory to track patch status.

### Real-Time Best Practices

- Patch Development first.
- Patch Testing after successful validation.
- Patch Production in controlled batches.
- Take EBS snapshots or application-consistent backups where required.
- Validate application health after reboot.
- Maintain a rollback or recovery plan.
- Use separate maintenance windows for critical production workloads.

**Interview Tip:** Patch Manager uses OS-specific patching mechanisms and supported repositories. It is not a replacement for application deployment or complete configuration management.

---

# 8. What Happens Internally When You Change an EC2 Instance Type?

### Interview Question

An application team requests an EC2 instance type upgrade because the current instance is experiencing high CPU and memory utilization.

For example, they want to change an instance from `t3.medium` to `m6i.large`.

What happens in the background when you change the instance type?

### Step-by-Step Procedure

**Step 1: Check Compatibility**

Before changing the instance type, verify:

- Supported instance families.
- Architecture compatibility.
- Virtualization type.
- ENI limits.
- EBS attachment limits.
- Availability Zone capacity.
- Instance type availability.

**Step 2: Stop the EC2 Instance**

For a standard instance-type change, stop the instance first.

**Step 3: Change Instance Type**

Navigate to:

```text
EC2
  → Instances
  → Select Instance
  → Actions
  → Instance Settings
  → Change Instance Type
```

Select the new instance type.

**Step 4: Start the Instance**

Start the EC2 instance after completing the change.

### What Happens in the Background?

1. The existing instance is stopped.
2. AWS releases the previous compute allocation.
3. AWS updates the instance's configured instance type.
4. When started, AWS allocates the new compute resources.
5. The instance boots using the new vCPU, memory and network configuration.
6. Existing EBS volumes remain attached, subject to compatibility and configuration.
7. The operating system starts with the new hardware configuration.

### Important Considerations

- Instance store data can be lost when an instance is stopped.
- EBS-backed root volumes persist.
- Public IPv4 addresses may change after stop/start.
- Elastic IP addresses remain associated unless disassociated.
- Private IPv4 addresses generally remain unchanged.
- Application downtime occurs during the stop/start process.
- Instance type changes can affect network bandwidth and EBS performance.

**Interview Tip:** For production workloads, consider launching a new instance using the desired instance type and performing a controlled migration or Auto Scaling replacement to minimize downtime.

---

# 9. What Security Tools Do You Use to Secure AWS Infrastructure?

### Interview Question

What security tools and services have you used to secure AWS infrastructure? How do you identify vulnerabilities, misconfigurations and potential security threats?

### Answer

I would implement a layered security strategy using AWS-native services and third-party security platforms.

### AWS-Native Security Services

| Service | Purpose |
|---|---|
| AWS IAM | Identity and access management |
| IAM Access Analyzer | Identify unintended external access |
| AWS CloudTrail | Audit API activity |
| Amazon GuardDuty | Threat detection |
| Amazon Inspector | Vulnerability assessment |
| AWS Security Hub | Centralized security findings |
| AWS Config | Configuration compliance |
| AWS WAF | Web application protection |
| AWS KMS | Encryption key management |
| AWS Secrets Manager | Secure secret storage |
| Amazon Macie | Sensitive data discovery in S3 |
| AWS Network Firewall | Network traffic inspection |

### Third-Party Tools

**1. Amazon Inspector**

- Vulnerability scanning.
- EC2 package vulnerability assessment.
- Container image vulnerability assessment.
- Supported code and dependency vulnerability assessments.

**2. Lacework / FortiCNAPP**

- Cloud security posture management.
- Workload vulnerability visibility.
- Cloud threat detection.
- Compliance monitoring.

**3. Vanta**

- Compliance automation.
- Security control monitoring.
- Audit evidence collection.
- Compliance frameworks such as SOC 2 and ISO 27001.

### Real-Time Scenario: Vulnerability Found in Production EC2

1. Identify the affected EC2 instance through Inspector.
2. Review the vulnerability severity and affected package.
3. Check the application impact.
4. Create a remediation plan.
5. Apply OS security patches using Systems Manager Patch Manager.
6. Validate the application.
7. Review the findings in Security Hub.
8. Track remediation until the vulnerability is resolved.

**Interview Tip:** Explain how you use security tools in day-to-day operations rather than just listing their names.

---

# 10. What Is the Difference Between Public IP and Elastic IP in AWS?

### Interview Question

Explain the difference between an automatically assigned Public IPv4 address and an Elastic IP address in AWS EC2.

### Answer

| Feature | Public IP | Elastic IP |
|---|---|---|
| Allocation | Automatically assigned | Explicitly allocated |
| Static | No | Yes |
| Persistence | May change after stop/start | Remains allocated until released |
| Reassignment | Not guaranteed | Can be reassociated |
| Cost | Public IPv4 charges apply | Public IPv4 charges apply |
| Use case | Temporary public connectivity | Stable public endpoint |

### Public IP

- Automatically assigned when the subnet and instance launch configuration permit it.
- Can change after an instance stop/start.
- Not suitable when a stable IP is required.

### Elastic IP

- Static public IPv4 address allocated to your AWS account.
- Can be associated with an EC2 instance or supported network interface.
- Can be reassociated when migrating workloads.

### Real-Time Scenario

An application is hosted on EC2, and external customers access it using a public IP address.

The organization requires the IP address to remain unchanged during instance replacement.

**Solution:**

1. Allocate an Elastic IP.
2. Associate it with the EC2 instance or appropriate network interface.
3. During migration, disassociate it from the old instance if necessary.
4. Associate it with the replacement instance.

**Important:** Elastic IPs are not automatically transferred during instance replacement. Also, consider using an Application Load Balancer or DNS-based architecture instead of exposing a single EC2 instance directly.

---

# 11. How Do You Troubleshoot an OS-Crashed EC2 Instance?

### Interview Question

A production EC2 instance is running in AWS, but the operating system has crashed and the application is unavailable.

How would you investigate and recover the instance while minimizing downtime?

### Step 1: Check EC2 Status Checks

Navigate to:

```text
EC2 → Instances → Status Checks
```

Check:

- System status check.
- Instance status check.

**System Status Check Failure:**

Possible AWS underlying infrastructure issue.

**Action:**

- Review AWS Health Dashboard.
- Consider EC2 instance recovery where supported.
- Stop/start or migrate the instance if appropriate.

**Instance Status Check Failure:**

Possible guest OS issue.

**Action:**

- Investigate OS logs.
- Check boot configuration.
- Check filesystem health.

### Step 2: Check System Logs

Navigate to:

```text
EC2 → Instances
    → Actions
    → Monitor and troubleshoot
    → Get system log
```

Review:

- Kernel panic.
- Boot failures.
- Filesystem errors.
- Out-of-memory errors.
- Driver failures.

### Step 3: Check EC2 Screenshot

Use:

```text
EC2 → Actions → Monitor and troubleshoot
    → Get instance screenshot
```

This helps identify boot-related or console-level errors.

### Step 4: Try Systems Manager

If SSM Agent and the required connectivity are working:

```text
Systems Manager → Session Manager
```

Try accessing the instance.

### Step 5: Use EC2 Serial Console

For supported instance types and operating systems, use EC2 Serial Console to investigate boot and OS-level problems.

### Step 6: Recover Using Root Volume

If the instance cannot boot:

1. Stop the affected instance.
2. Create an EBS snapshot of the root volume.
3. Detach the root volume.
4. Attach it to a healthy recovery instance in the same Availability Zone.
5. Mount the filesystem.
6. Investigate and fix the OS issue.

Example:

```bash
lsblk
mkdir /mnt/recovery
mount /dev/xvdf1 /mnt/recovery
```

Device names and partitions must be verified before mounting.

Investigate:

- `/etc/fstab`
- Bootloader configuration.
- Filesystem errors.
- Incorrect kernel parameters.
- Missing system files.
- Disk space.

### Step 7: Restore the Instance

1. Correct the identified problem.
2. Unmount the recovery filesystem.
3. Detach the volume.
4. Reattach it as the root volume to the original instance.
5. Start the instance.
6. Validate OS and application health.

### Important Interview Points

- Preserve snapshots before recovery operations.
- Avoid unnecessary instance termination.
- Check whether the workload can be recovered from an AMI or Auto Scaling Group.
- Coordinate with application owners before performing disruptive actions.
- Identify whether the problem is AWS infrastructure, OS, storage or application-related.

---

# 12. AWS EC2 Image Builder – Create a Custom Golden AMI

### Interview Question

Your organization wants to maintain a standardized Ubuntu Golden AMI containing required developer tools and security packages.

How would you automate Golden AMI creation using AWS EC2 Image Builder?

### Architecture

```text
IAM Role
   |
   v
Image Builder Component
   |
   v
Image Recipe
   |
   v
Infrastructure Configuration
   |
   v
Image Pipeline
   |
   v
Temporary Build EC2
   |
   v
Install and Configure Packages
   |
   v
Image Validation
   |
   v
Golden AMI Creation
   |
   v
Temporary EC2 Termination
```

## Step 1: Create IAM Role

Navigate to:

```text
IAM → Roles → Create Role
```

Role name:

```text
ImageBuilderRole
```

Configure the required EC2 Image Builder permissions and instance profile.

For the build instance, attach:

```text
AmazonSSMManagedInstanceCore
EC2InstanceProfileForImageBuilder
```

**Important:** These are policies commonly associated with the EC2 Image Builder instance profile. The Image Builder service also requires an appropriate service role and permissions for infrastructure, image creation, distribution and logging.

## Step 2: Create Image Builder Component

Navigate to:

```text
EC2 → Image Builder → Components
    → Create component
```

Configure:

| Field | Value |
|---|---|
| Component name | dev-patching-app-v1 |
| Component version | 1.0.1 |
| Description | Developer tools and packages version 1.0.1 |
| Image OS | Linux |
| Document content | YAML |

### Component YAML

```yaml
name: dev-patching-app
description: Install developer tools and required packages
schemaVersion: 1.0

phases:
  - name: build
    steps:
      - name: InstallPackages
        action: ExecuteBash
        inputs:
          commands:
            - sudo apt-get update -y
            - sudo apt-get install -y nginx openssl

  - name: validate
    steps:
      - name: VerifyPackages
        action: ExecuteBash
        inputs:
          commands:
            - nginx -v
            - openssl version
```

Save the component.

**Note:** Use Ubuntu as the base OS because the component uses `apt-get`.

## Step 3: Create Image Recipe

Navigate to:

```text
EC2 → Image Builder → Image Recipes
    → Create Image Recipe
```

Configure:

| Field | Value |
|---|---|
| Name | dev-patching-app-image-recipe-v1 |
| Version | 1.0.1 |
| Description | dev-patching-app-image-recipe-v1 |
| Image OS | Linux |
| Image Origin | Quick Start |
| Image | Ubuntu managed AMI |
| Versioning | Latest approved version |

### Add Build Component

1. Navigate to Build Components.
2. Select Add Build Components.
3. Choose Owned by me.
4. Select `dev-patching-app-v1`.
5. Select the required component version.
6. Add the component to the recipe.

Finally, create the image recipe.

## Step 4: Create Infrastructure Configuration

Navigate to:

```text
EC2 → Image Builder
    → Infrastructure configurations
    → Create infrastructure configuration
```

Configure:

| Field | Value |
|---|---|
| Name | dev-patching-app-infra-config-v1 |
| Description | dev-patching-app-infra-config-v1 |
| IAM Instance Profile | Image Builder instance profile |
| Instance Type | t2.micro (if supported and suitable) |
| VPC | Your VPC |
| Subnet | Your subnet |
| Security Group | Your security group |
| Key Pair | Optional |
| SNS Topic | Optional |
| S3 Logging | Optional |

**Important:** Ensure the build instance can access package repositories and required AWS services.

Create the infrastructure configuration.

## Step 5: Create Image Pipeline

Navigate to:

```text
EC2 → Image Builder → Image Pipelines
    → Create pipeline
```

### Step 5.1: Specify Pipeline Details

| Field | Value |
|---|---|
| Pipeline name | dev-image-pipeline-v1 |
| Description | dev-image-pipeline-v1 |
| Enhanced metadata collection | Enabled |
| Schedule | Manual or scheduled |

### Step 5.2: Choose Recipe

Select:

```text
Use existing recipe
```

Recipe:

```text
dev-patching-app-image-recipe-v1
```

### Step 5.3: Define Image Creation Process

Select:

```text
Default workflows
```

### Step 5.4: Infrastructure Configuration

Select:

```text
dev-patching-app-infra-config-v1
```

### Step 5.5: Distribution Settings

Select service default distribution settings for practice.

For production, configure target Regions, AMI naming, encryption and permissions as required.

### Step 5.6: Review and Create Pipeline

Review the configuration and click Create Pipeline.

## Step 6: Execute Image Pipeline

Navigate to:

```text
EC2 → Image Builder → Image Pipelines
```

1. Select `dev-image-pipeline-v1`.
2. Click Actions.
3. Select Run Pipeline.
4. Monitor the pipeline execution.

## Step 7: Monitor Image Creation

Navigate to:

```text
Image Builder
    → Image Pipelines
    → dev-image-pipeline-v1
    → Output Images
```

Open the running image build.

Monitor:

- Build instance launch.
- Component execution.
- Package installation.
- Image testing.
- AMI creation.
- Distribution.
- Build instance termination.

After successful execution, the new AMI will be available under:

```text
EC2 → AMIs → Owned by me
```

You can use this AMI to launch new EC2 instances.

## Step 8: Release a New Golden AMI Version

Suppose the application team requires an updated AMI containing a new version of the developer tools.

Procedure:

1. Create a new component version, for example `1.0.2`.
2. Update the package installation commands.
3. Create a new image recipe version.
4. Attach the updated component.
5. Update the existing pipeline to use the new recipe version.
6. Execute the pipeline.
7. Validate the generated AMI.
8. Approve and distribute the new AMI.

**Important:** Creating a new component version alone does not automatically make the pipeline use it. Update the recipe and pipeline configuration accordingly.

### Real-Time Benefits of EC2 Image Builder

- Standardized Golden AMIs.
- Automated OS and package installation.
- Repeatable image creation.
- Security hardening.
- Reduced manual configuration.
- Version-controlled AMI releases.
- Multi-Region AMI distribution.
- Improved deployment consistency.

---

# Final Quick Revision – AWS Experienced Cloud Engineer

| No. | Interview Topic | Key AWS Services |
|---:|---|---|
| 1 | Provision 500 EC2 across 5 Regions | Terraform, Launch Templates, ASG, User Data |
| 2 | Centralized EC2 management | Systems Manager |
| 3 | Golden AMI automation and tagging governance | Image Builder, Organizations, Config, EventBridge |
| 4 | EC2 connectivity troubleshooting | VPC, SG, NACL, Flow Logs, Reachability Analyzer |
| 5 | EC2 crash during EBS attachment | EC2, EBS, CloudWatch, Serial Console |
| 6 | Patching thousands of EC2 instances | SSM Patch Manager, State Manager |
| 7 | Automated OS and security patching | SSM, Maintenance Windows, Patch Baselines |
| 8 | Change EC2 instance type | EC2, EBS, Instance Families |
| 9 | Infrastructure security | Inspector, GuardDuty, Security Hub, Lacework, Vanta |
| 10 | Public IP vs Elastic IP | EC2, Elastic IP |
| 11 | OS crashed EC2 recovery | EC2, EBS Snapshots, Serial Console |
| 12 | Golden AMI creation | EC2 Image Builder, IAM, S3 |

## Important Interview Preparation Strategy

For every scenario-based AWS question, structure your response in this order:

1. **Understand the problem:** Clarify the business impact and symptoms.
2. **Investigate:** Identify the AWS service, resource and configuration involved.
3. **Troubleshoot:** Explain the exact checks and commands.
4. **Implement:** Describe the step-by-step solution.
5. **Validate:** Explain how you confirm the issue is resolved.
6. **Prevent recurrence:** Explain automation, monitoring and governance.

**Experienced Cloud Engineer expectation:** Interviewers generally look for practical troubleshooting, AWS service knowledge, automation, production change management, high availability and the ability to identify root causes rather than simply listing AWS services.

# AWS Centralized Resource Tagging & Cost Optimization – Scenario-Based Interview

## Interview Question

AWS monthly expenditure has increased by 40%. The organization manages 500+ EC2 instances, RDS databases, EBS volumes, load balancers and other AWS resources across multiple AWS accounts and Regions.

Many resources do not have standardized tags, making it difficult to identify resource ownership, application costs and environment-wise expenditure.

**How would you implement a centralized tagging solution to improve cost visibility, resource ownership and cost optimization?**

## Answer: Step-by-Step Implementation

### Step 1: Establish a Standard Tagging Policy

Define mandatory tags across all AWS resources.

| Tag Key | Example Value |
|---|---|
| Environment | Production |
| Application | Informatica |
| Owner | Murali |
| SupportTeam | LinuxOps |
| CostCenter | CC1001 |
| BusinessUnit | IT |

Example EC2 tags:

```text
Environment = Production
Application = Informatica
Owner       = Murali
SupportTeam = LinuxOps
CostCenter  = CC1001
```

### Step 2: Enable AWS Resource Explorer

Use AWS Resource Explorer to discover supported AWS resources across multiple Regions.

**Console Procedure:**

1. Open AWS Resource Explorer.
2. Enable Resource Explorer in all required Regions.
3. Select a central aggregator Region, e.g. `us-east-1`.
4. Enable cross-Region search.
5. Navigate to Views → Create View.
6. View name: `AllResources`.
7. Leave resource filters empty.
8. Set the view as the default view.

**Purpose:**
- Centralized resource discovery.
- Identify existing resource tags.
- Search resources across Regions.
- Maintain resource inventory.

**Note:** Resource Explorer discovers resources but does not automatically tag them or identify underutilized resources.

### Step 3: Identify Resources With Missing Tags

Use the following AWS services:

- AWS Resource Explorer – Discover resources.
- Resource Groups & Tag Editor – Inspect and manage tags.
- AWS Config – Identify non-compliant resources.
- Service-specific APIs – Discover resources not covered by the Tagging API.

Identify missing or incorrect tags such as Environment, Owner and CostCenter.

Generate an inventory report before applying changes.

### Step 4: Automate Tagging Using Python and Boto3

Develop a Python script to automate resource discovery and tagging.

**Implementation logic:**

```text
AWS Resource Explorer
        |
        v
Discover Resources
        |
        v
Retrieve Existing Tags
        |
        v
Identify Missing Tags
        |
        v
Determine Correct Tag Values
        |
        v
Generate Tagging Report
        |
        v
Dry-Run Validation
        |
        v
Apply Approved Tags
        |
        v
Verify Tagging Results
```

**AWS APIs involved:**

| API | Purpose |
|---|---|
| Resource Explorer Search | Discover resources |
| GetResources | Retrieve existing tags |
| TagResources | Apply tags |
| EC2 DescribeInstances | Retrieve EC2 details |
| RDS DescribeDBInstances | Retrieve RDS details |

Example:

If an EC2 instance has the name:

```text
prod-inf-web01
```

The script can propose:

```text
Environment = Production
Application = Informatica
Owner       = LinuxOps
CostCenter  = CC1001
```

Use approved naming conventions or CMDB mappings to determine tag values. Do not blindly assign tags based on ambiguous names.

### Step 5: Deploy Automation Using AWS Lambda

Instead of executing Python scripts manually, deploy the tagging automation through Lambda.

**Procedure:**

1. Create an IAM execution role for Lambda.
2. Grant required permissions:
   - Resource Explorer search.
   - Resource Groups Tagging API read/write.
   - EC2 DescribeInstances.
   - RDS DescribeDBInstances.
   - CloudWatch Logs.
3. Deploy the Python Boto3 script.
4. Configure environment variables:

```text
VIEW_ARN = Resource Explorer View ARN
DRY_RUN  = true
```

5. Execute a test invocation.
6. Review tagging changes in CloudWatch Logs.
7. Obtain approval.
8. Change `DRY_RUN=false` to apply approved tags.

### Step 6: Implement Cross-Account Tagging

For multiple AWS accounts, use AWS Organizations with centralized automation.

**Procedure:**

1. Create a central AWS account for automation.
2. Create cross-account IAM roles in member accounts.
3. Allow the central Lambda execution role to assume these roles.
4. Use AWS STS AssumeRole to obtain temporary credentials.
5. Execute the tagging script across member accounts and Regions.
6. Aggregate tagging reports centrally.

**Architecture:**

```text
Central AWS Account
        |
        v
AWS Lambda
        |
        v
AWS STS AssumeRole
        |
        +------ AWS Account A
        |          |
        |          +-- Multiple Regions
        |
        +------ AWS Account B
        |          |
        |          +-- Multiple Regions
        |
        +------ AWS Account C
                   |
                   +-- Multiple Regions
```

### Step 7: Implement Continuous Tagging Compliance

Avoid depending only on scheduled tagging scripts.

| AWS Service | Purpose |
|---|---|
| AWS Organizations Tag Policies | Standardize tag keys and allowed values |
| AWS Config | Detect missing/non-compliant tags |
| Amazon EventBridge | Capture supported resource creation events |
| AWS Lambda | Automatically apply approved tags |
| IAM / SCP | Enforce mandatory request tags where supported |

**Real-time scenario:**

An administrator manually creates an EC2 instance through the AWS Console.

1. CloudTrail records the API activity.
2. EventBridge detects the relevant supported creation event.
3. Lambda receives the event.
4. Lambda identifies the resource.
5. Lambda retrieves approved tagging information.
6. Lambda applies the required tags.
7. CloudWatch records execution results.

**Note:** Event-driven automation should be supplemented with AWS Config compliance checks to identify resources missed by event-based tagging.

### Step 8: Activate Cost Allocation Tags

After implementing standardized tagging:

1. Open AWS Billing and Cost Management.
2. Navigate to Cost Allocation Tags.
3. Activate the required user-defined tags.
4. Allow cost data to become available.
5. Open Cost Explorer.
6. Group expenditure by Environment, Application, Owner and CostCenter.

**Example:**

| Environment | Monthly Cost |
|---|---:|
| Production | $15,000 |
| Development | $5,000 |
| Testing | $3,000 |
| Staging | $2,000 |
| **Total** | **$25,000** |

This provides visibility into which applications and environments consume the highest AWS expenditure.

### Step 9: Identify Cost Optimization Opportunities

Tagging improves cost visibility. Actual cost reduction requires additional analysis.

| Resource | Optimization |
|---|---|
| EC2 | Identify idle and underutilized instances |
| EBS | Identify unattached and unused volumes |
| RDS | Right-size database instances |
| NAT Gateway | Analyze data processing charges |
| Load Balancers | Identify unused load balancers |
| S3 | Implement lifecycle policies |
| EC2 | Evaluate Savings Plans / Reserved Instances |
| Non-production EC2 | Implement scheduled start/stop |

Use AWS Compute Optimizer, Cost Explorer and CloudWatch metrics to identify opportunities.

### Step 10: Configure Cost Monitoring and Alerts

Implement AWS Budgets to monitor monthly expenditure.

Example:

```text
Monthly Budget: $25,000

Alert 1: 80% utilization
Alert 2: 90% utilization
Alert 3: 100% utilization
```

Configure SNS notifications to alert application owners and infrastructure teams.

---

## Important Follow-up Interview Questions

### Q1. What if an EC2 instance does not have a Name tag or naming convention?

I would investigate CMDB records, deployment metadata, CloudTrail creation activity, subnet configuration and application ownership records.

I would not automatically assign Production or Development based on assumptions. Unidentified resources would be sent for manual validation.

### Q2. Does AWS Resource Explorer automatically tag resources?

No. Resource Explorer discovers and indexes supported AWS resources. We need Boto3, Resource Groups Tagging API, Lambda or service-specific APIs to apply tags.

### Q3. Will EC2 instance tags automatically propagate to attached EBS volumes?

No. EC2 tags do not automatically propagate to EBS volumes.

Configure EC2 Launch Template TagSpecifications to tag both EC2 instances and EBS volumes during provisioning. Existing volumes require separate tagging automation.

### Q4. Can AWS Organizations Tag Policies reject EC2 creation when mandatory tags are missing?

Not universally. Tag Policies standardize tag keys and allowed values for supported resource types.

Use IAM policies and SCPs with appropriate `aws:RequestTag` and `aws:TagKeys` conditions for preventive enforcement where supported.

### Q5. How do you automatically tag resources created manually through AWS Console?

Use CloudTrail events, EventBridge and Lambda for supported resource creation operations. Supplement this with AWS Config to detect resources with missing tags.

### Q6. How do you allocate costs for shared infrastructure?

For shared NAT Gateways, Transit Gateways and Application Load Balancers, use AWS Cost and Usage Reports or AWS Data Exports along with service usage metrics.

Implement showback or chargeback based on actual consumption wherever possible.

---

## Two-Minute Interview Summary

"I would approach this in four phases.

**First, Resource Discovery:** I would enable AWS Resource Explorer across all required Regions and establish a centralized resource inventory. I would identify missing or inconsistent tags using Resource Explorer, Tag Editor, AWS Config and service-specific APIs.

**Second, Automated Tagging:** I would establish standardized tags such as Environment, Application, Owner, SupportTeam and CostCenter. I would develop a Python Boto3 script to discover resources, inspect existing tags and apply approved missing tags. I would deploy this through Lambda and use STS AssumeRole for cross-account automation.

**Third, Governance:** I would implement AWS Organizations Tag Policies, IAM controls, AWS Config and EventBridge to continuously monitor tagging compliance and automate remediation, including resources created manually through the AWS Console.

**Fourth, Cost Optimization:** I would activate cost allocation tags in AWS Billing and use Cost Explorer to identify expenditure by application, environment and cost center. I would then use Compute Optimizer and CloudWatch to identify idle EC2 instances, unattached EBS volumes and underutilized RDS instances. Finally, I would configure AWS Budgets and SNS alerts to prevent unexpected cost increases."

---

## Quick Revision – AWS Services

| AWS Service | Responsibility |
|---|---|
| AWS Organizations | Multi-account governance |
| AWS Resource Explorer | Resource discovery |
| Resource Groups Tag Editor | Resource tag management |
| Python / Boto3 | Tagging automation |
| AWS Lambda | Execute automation |
| AWS STS | Cross-account access |
| Amazon EventBridge | Event-driven automation |
| AWS Config | Tag compliance |
| AWS Tag Policies | Standardize tags |
| Cost Explorer | Cost analysis |
| AWS Budgets | Spending alerts |
| Compute Optimizer | Resource optimization |
| CloudWatch | Resource monitoring |

**Remember the implementation flow:**

`Resource Discovery → Standardized Tagging → Automated Remediation → Cost Allocation → Cost Optimization → Continuous Governance`
