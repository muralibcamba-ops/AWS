# AWS EC2 Image Builder – Custom AMI Creation

## Objective

Create a custom Ubuntu AMI with developer tools (Nginx and OpenSSL) pre-installed using AWS EC2 Image Builder.

## Architecture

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
Temporary EC2 Build Instance
   |
   v
Install Nginx + OpenSSL
   |
   v
Custom AMI Creation
   |
   v
AMI available under My AMIs
```

## 1. Create IAM Role

**Console:** IAM → Roles → Create role

- Trusted entity: AWS service
- Use case: EC2
- Role name: `ImageBuilderRole`

Attach the following AWS-managed policies:

- `AmazonSSMManagedInstanceCore`
- `EC2InstanceProfileForImageBuilder`

Create the role.

![IAM Role – ImageBuilderRole](images/01-iam-role.png)

## 2. Create Image Builder Component

**Console:** EC2 Image Builder → Components → Create component

| Parameter | Value |
|---|---|
| Component name | `dev-patching-app-v1` |
| Component version | `1.0.1` |
| Description | This AMI contains some developer tools and its version is 1.0.1 |
| Image Operating System | Linux |
| Document content | Define document content |

Select YAML and provide the following:

```yaml
schemaVersion: 1.0

phases:
  - name: build
    steps:
      - name: InstallPackages
        action: ExecuteBash
        inputs:
          commands:
            - apt-get update -y
            - apt-get install -y nginx openssl
```

Click **Create component**.

![Image Builder Component](images/02-image-builder-component.png)

## 3. Create Image Recipe

**Console:** EC2 Image Builder → Image recipes → Create image recipe

### Recipe details

| Parameter | Value |
|---|---|
| Name | `dev-patching-app-image-recipe-v1` |
| Version | `1.0.1` |
| Description | `dev-patching-app-image-recipe-v1` |
| Select Image | Managed images |
| Image Operating System | Ubuntu |
| Image Origin | Quick start (Amazon-managed) |
| Image Name | Select Ubuntu N-1 version |
| Versioning Options | Use latest version available |

### Instance Configuration
Leave everything as default.

### Working Directory
Leave everything as default.

### Components

1. Expand **Build Components – Optional**.
2. Click **Add Build Components**.
3. Select **Owned by me**.
4. Versioning option: Specify component version.
5. Select **Use latest version**.
6. Select `dev-patching-app-v1`.
7. Click **Add to recipe**.

Finally, scroll down and click **Create recipe**.

![Image Recipe](images/03-image-recipe.png)

## 4. Create Infrastructure Configuration

**Console:** EC2 Image Builder → Infrastructure configurations → Create infrastructure configuration

### General details

| Parameter | Value |
|---|---|
| Name | `dev-patching-app-infra-config-v1` |
| Description | `dev-patching-app-infra-config-v1` |
| IAM Role / Instance Profile | `ImageBuilderRole` |

### AWS Infrastructure

| Parameter | Value |
|---|---|
| Instance type | Preferred instance type (e.g. t2.micro, if supported) |
| SNS Topic | Leave blank for practice |
| VPC | Select your VPC |
| Subnet | Select your subnet |
| Security Group | Select your security group |
| Terminate instance on failure | Keep enabled for automatic cleanup |
| Key pair | Optional; select if SSH access is required |
| Logs → S3 Destination | Optional |
| Infrastructure Tags | Optional |
| Tags | Optional |

**Note:** The build instance requires outbound connectivity to AWS services and Ubuntu package repositories.

Click **Create infrastructure configuration**.

![Infrastructure Configuration](images/04-infrastructure-configuration.png)

## 5. Create Image Pipeline

**Console:** EC2 Image Builder → Image pipelines → Create pipeline

### Step 1: Specify pipeline details

| Parameter | Value |
|---|---|
| Name | `dev-image-pipeline-v1` |
| Description | `dev-image-pipeline-v1` |
| Enhanced metadata collection | Keep enabled |

**Build Schedule options:**
- Schedule Builder (Automatic)
- CRON Expression (Automatic)
- Manual

For practice, select **Manual** to trigger the pipeline when required. For automated recurring builds, configure a schedule and enable scheduled execution.

### Step 2: Choose recipe

- Select: Use existing recipe
- Recipe name: `dev-patching-app-image-recipe-v1`
- Click **Next**.

### Step 3: Define image creation process

- Type: Default workflows
- Click **Next**.

### Step 4: Define infrastructure configuration

- Select: Use existing infrastructure configuration
- Configuration name: `dev-patching-app-infra-config-v1`
- Click **Next**.

### Step 5: Define distribution settings

- Select: Create distribution settings using service default
- Click **Next**.

### Step 6: Review

Review the configuration and click **Create pipeline**.

![Image Pipeline Configuration](images/05-image-pipeline-configuration.png)

## 6. Execute Image Pipeline

**Console:** EC2 Image Builder → Image pipelines

1. Select `dev-image-pipeline-v1`.
2. Click **Actions**.
3. Select **Run pipeline**.
4. Confirm execution.

![Run Image Pipeline](images/06-run-image-pipeline.png)

## 7. Monitor Image Creation

**Console:** EC2 Image Builder → Image pipelines → `dev-image-pipeline-v1`

1. Navigate to **Output images**.
2. Click the running image job link (example: `1.0.1/1`).
3. Open **Workflows**.
4. Monitor the build stages.

Expected workflow:

1. Temporary EC2 build instance is launched.
2. Build environment is configured.
3. Custom component executes.
4. Nginx and OpenSSL are installed.
5. Custom AMI is created.
6. Temporary build instance is terminated.

![Image Builder Workflow](images/07-image-builder-workflow.png)

## 8. Verify Custom AMI

**Console:** EC2 → AMIs → My AMIs

The newly created AMI should be available with state **Available**.

Launch a test EC2 instance using this AMI and verify the installed packages:

```bash
systemctl status nginx
openssl version
dpkg -l | grep nginx
curl -I http://localhost
```

Expected Nginx response:

```text
HTTP/1.1 200 OK
```

![Custom AMI in My AMIs](images/08-custom-ami.png)

## 9. Release a New AMI Version

If a new AMI version is required:

1. Create a new component (e.g. `dev-patching-app-v2`, version `1.0.2`).
2. Update the component with the required package installation commands.
3. Create a new image recipe (e.g. `dev-patching-app-image-recipe-v2`, version `1.0.2`).
4. Attach the new component to the new recipe.
5. Update the existing pipeline `dev-image-pipeline-v1` to use the new recipe.
6. Execute the same pipeline using **Actions → Run pipeline**.

The pipeline will create a new AMI using the updated component and recipe.

**Important:** Keep the previous AMI version until the newly created AMI has been validated.

## Key Interview Points

| Resource | Purpose |
|---|---|
| IAM Role | Provides permissions to the Image Builder build instance |
| Component | Defines software installation and configuration steps |
| Image Recipe | Defines the base AMI and components |
| Infrastructure Configuration | Defines the build EC2 instance, IAM instance profile and networking |
| Image Pipeline | Automates the AMI creation process |
| Workflow | Executes and tracks the image build stages |
| AMI | Final reusable custom machine image |

**Important:** Image Builder automates the creation, testing and distribution of customized AMIs. It helps maintain consistent, versioned and repeatable golden images.

#######################################################################################################################################################
## AWS Interview Scenario: Automated Golden AMI Creation and Multi-Region EC2 Deployment

Your organization needs to deploy **500 EC2 instances across five AWS Regions**, with 100 instances in each Region. Each Region requires a customized Golden AMI containing specific OS patches, security configurations, application packages, and monitoring agents.

How would you design an **end-to-end automated solution using AWS-native services** to:

1. Build customized Golden AMIs using EC2 Image Builder.
2. Automate OS patching, package installation, application configuration, and security hardening.
3. Validate and approve AMIs before production deployment.
4. Distribute the approved AMIs across five AWS Regions.
5. Deploy 100 EC2 instances per Region using Launch Templates and Auto Scaling Groups.
6. Automate the deployment workflow using EventBridge, Step Functions, Lambda, and CloudFormation StackSets.
7. Monitor deployment health, troubleshoot failures, and implement rollback using previous approved AMI versions.

Explain the architecture, AWS services involved, implementation steps, security considerations, and how you would ensure zero or minimal downtime during deployment.

# AWS Scenario: Automated Golden AMI Creation, Multi-Region Distribution, and Mass EC2 Deployment

## 1. Interview Scenario

**Requirement:**

Deploy 500 EC2 instances across five AWS Regions.

- Each Region must host 100 EC2 instances.
- Each Region will use its own customized Golden AMI.
- Each Golden AMI must undergo installation, configuration, validation, and approval before deployment.
- The complete process should be automated using AWS-native services.

**Objective:** Build a centralized, repeatable, secure, and scalable AMI creation and deployment process.

---

## 2. Proposed AWS Architecture

Use the following AWS-native services:

| AWS Service                              | Purpose                                                       |
| ---------------------------------------- | ------------------------------------------------------------- |
| EC2 Image Builder                        | Build and maintain Golden AMIs                                |
| Image Builder Components                 | Install packages and configure the OS                         |
| Image Recipes                            | Define base AMI and components                                |
| Image Builder Pipelines                  | Automate AMI creation                                         |
| Image Builder Distribution Configuration | Copy AMIs to multiple Regions                                 |
| Systems Manager (SSM)                    | Configuration management and validation                       |
| EventBridge                              | Trigger automation based on pipeline events                   |
| Step Functions                           | Orchestrate approval and deployment workflow                  |
| Lambda                                   | Handle approval checks and deployment coordination            |
| CloudFormation StackSets                 | Deploy infrastructure across multiple Regions                 |
| Launch Templates                         | Define AMI, instance type, security groups, and configuration |
| Auto Scaling Groups (ASG)                | Launch and maintain 100 EC2 instances per Region              |
| CloudWatch                               | Monitor deployment and instance health                        |
| SNS                                      | Send pipeline and deployment notifications                    |

---

## 3. High-Level Architecture Flow

```text
        Centralized AWS Account
                  |
                  v
          EC2 Image Builder
                  |
          Image Builder Components
          - OS Patching
          - Package Installation
          - Security Hardening
          - Application Installation
          - Configuration
                  |
                  v
           Image Recipes
                  |
                  v
          Image Builder Pipelines
                  |
                  v
          Build and Test Golden AMIs
                  |
                  v
          AMI Validation / Approval
                  |
                  v
       Multi-Region AMI Distribution
                  |
       +----------+----------+----------+----------+
       |          |          |          |          |
       v          v          v          v          v
    Region 1   Region 2   Region 3   Region 4   Region 5
    AMI-1      AMI-2      AMI-3      AMI-4      AMI-5
       |          |          |          |          |
       v          v          v          v          v
   Launch      Launch     Launch     Launch     Launch
   Template    Template   Template   Template   Template
       |          |          |          |          |
       v          v          v          v          v
      ASG        ASG        ASG        ASG        ASG
    100 EC2    100 EC2    100 EC2    100 EC2    100 EC2
       |          |          |          |          |
       +----------+----------+----------+----------+
                          |
                          v
                 CloudWatch Monitoring
```

---

## 4. Step 1: Create IAM Roles and Permissions

Create the required IAM roles for EC2 Image Builder and deployment automation.

### EC2 Image Builder Instance Profile

**Console:** IAM → Roles → Create role

Example role:

`ImageBuilderRole`

Attach the required AWS-managed policies:

- `AmazonSSMManagedInstanceCore`
- `EC2InstanceProfileForImageBuilder`

This role allows Image Builder build instances to communicate with Systems Manager and perform the required image-building operations.

### Automation Permissions

Create separate least-privilege roles for:

- Step Functions
- Lambda
- EC2 Image Builder service
- CloudFormation StackSets, if used

Grant only the permissions required for image creation, AMI distribution, launch template updates, and deployment.

---

## 5. Step 2: Create Image Builder Components

**Console:** EC2 → EC2 Image Builder → Components → Create component

Create reusable components for installation and configuration.

Example component names:

| Component                 | Purpose                          |
| ------------------------- | -------------------------------- |
| `linux-os-patching`       | Install approved OS patches      |
| `install-common-packages` | Install required packages        |
| `security-hardening`      | Apply security configurations    |
| `install-application`     | Install application dependencies |
| `configure-monitoring`    | Install monitoring agents        |

### Example: Ubuntu Component YAML

```yaml
name: install-common-packages
description: Install common Linux packages
schemaVersion: 1.0

phases:
  - name: build
    steps:
      - name: InstallPackages
        action: ExecuteBash
        inputs:
          commands:
            - apt-get update -y
            - apt-get install -y nginx openssl curl
```

Create separate components for application-specific configurations.

**Important:** Components should be version-controlled and tested before being included in production image recipes.

---

## 6. Step 3: Create Regional Image Recipes

Create five Image Builder recipes if each Region requires a different customized Golden AMI.

**Console:** EC2 Image Builder → Image recipes → Create image recipe

Example:

| Region   | Recipe Name            | Base Image   |
| -------- | ---------------------- | ------------ |
| Region 1 | `golden-ami-recipe-r1` | Ubuntu       |
| Region 2 | `golden-ami-recipe-r2` | RHEL         |
| Region 3 | `golden-ami-recipe-r3` | Amazon Linux |
| Region 4 | `golden-ami-recipe-r4` | Ubuntu       |
| Region 5 | `golden-ami-recipe-r5` | RHEL         |

Add the required components to each recipe.

For example:

```text
Base AMI
   |
   +-- OS Patching
   |
   +-- Common Packages
   |
   +-- Security Hardening
   |
   +-- Application Installation
   |
   +-- Monitoring Configuration
   |
   v
Customized Golden AMI
```

Each recipe should have a controlled version number.

Example: `1.0.0`, `1.0.1`, `1.0.2`.

---

## 7. Step 4: Configure Image Builder Pipelines

**Console:** EC2 Image Builder → Image pipelines → Create pipeline

Create one pipeline per regional AMI, or use a centrally managed pipeline design with separate regional recipes and distribution configurations.

Example pipeline names:

- `golden-ami-pipeline-r1`
- `golden-ami-pipeline-r2`
- `golden-ami-pipeline-r3`
- `golden-ami-pipeline-r4`
- `golden-ami-pipeline-r5`

Configure:

- Image recipe
- Infrastructure configuration
- Distribution configuration
- Build schedule
- Image testing workflow

Image Builder launches temporary EC2 instances to build and test the images.

After successful execution, the resulting AMI is available for distribution.

---

## 8. Step 5: Validate and Approve Golden AMIs

Do not deploy newly created AMIs directly into production.

Perform validation before approval.

### Validation checklist

- Confirm OS version and kernel.
- Verify required packages and application dependencies.
- Check security hardening configurations.
- Verify monitoring and logging agents.
- Confirm services start successfully.
- Perform application health checks.
- Verify SSM connectivity.
- Check vulnerability and compliance requirements.

Use Image Builder test components and Systems Manager Automation or Run Command for additional validation.

### Approval workflow

Use EventBridge to detect successful Image Builder pipeline execution.

Trigger Step Functions to:

1. Retrieve the newly created AMI details.
2. Perform required validation checks.
3. Send an approval notification using SNS or an integrated approval process.
4. Wait for authorized approval.
5. Start the AMI distribution and deployment workflow.

**Important:** Keep production deployment separate from image creation. Only approved AMI versions should be promoted.

---

## 9. Step 6: Distribute Golden AMIs Across Five Regions

**Console:** EC2 Image Builder → Distribution settings → Create distribution configuration

Configure the destination Regions.

Example:

| Source Region | Destination Region | AMI          |
| ------------- | ------------------ | ------------ |
| Region 1      | Region 1           | Golden AMI 1 |
| Region 2      | Region 2           | Golden AMI 2 |
| Region 3      | Region 3           | Golden AMI 3 |
| Region 4      | Region 4           | Golden AMI 4 |
| Region 5      | Region 5           | Golden AMI 5 |

Use Image Builder distribution configurations to copy AMIs to the required Regions.

If the build occurs in a central Region, distribute the relevant regional AMIs to their target Regions.

**Important considerations:**

- AMI IDs are Region-specific.
- Ensure the AMI and its associated snapshots are available in the destination Region.
- Configure KMS permissions and key policies if using encrypted AMIs.
- Use consistent AMI naming and versioning.

Example AMI naming:

```text
golden-ami-ubuntu-r1-v1.0.0
golden-ami-rhel-r2-v1.0.0
golden-ami-amazonlinux-r3-v1.0.0
```

---

## 10. Step 7: Create Launch Templates in Each Region

**Console:** EC2 → Launch Templates → Create launch template

Create one launch template per Region, referencing its approved Golden AMI.

Example:

| Region   | Launch Template | AMI          |
| -------- | --------------- | ------------ |
| Region 1 | `lt-golden-r1`  | Golden AMI 1 |
| Region 2 | `lt-golden-r2`  | Golden AMI 2 |
| Region 3 | `lt-golden-r3`  | Golden AMI 3 |
| Region 4 | `lt-golden-r4`  | Golden AMI 4 |
| Region 5 | `lt-golden-r5`  | Golden AMI 5 |

Configure:

- Approved AMI ID
- Instance type
- Security groups
- IAM instance profile
- EBS volumes
- User Data, if required
- Resource tags
- Monitoring settings

Use CloudFormation StackSets to deploy the regional infrastructure consistently across multiple AWS accounts and Regions.

---

## 11. Step 8: Deploy 100 EC2 Instances Per Region

Use Auto Scaling Groups to deploy and manage the EC2 fleet.

**Console:** EC2 → Auto Scaling Groups → Create Auto Scaling group

Create one ASG per Region.

Example:

| Region    | ASG Name        | Desired Capacity | Minimum | Maximum |
| --------- | --------------- | ---------------: | ------: | ------: |
| Region 1  | `asg-golden-r1` |              100 |     100 |     100 |
| Region 2  | `asg-golden-r2` |              100 |     100 |     100 |
| Region 3  | `asg-golden-r3` |              100 |     100 |     100 |
| Region 4  | `asg-golden-r4` |              100 |     100 |     100 |
| Region 5  | `asg-golden-r5` |              100 |     100 |     100 |
| **Total** |                 |          **500** | **500** | **500** |

Configure:

- Correct regional launch template
- Subnets across multiple Availability Zones
- Health checks
- Health check grace period
- Instance warm-up
- Desired, minimum, and maximum capacity
- CloudWatch alarms

### Deployment strategy

Do not launch all 500 instances simultaneously without validation.

Use a controlled rollout:

1. Deploy to Region 1.
2. Validate instance health and application functionality.
3. Continue with the next Region.
4. Monitor each deployment.
5. Stop the rollout if health checks fail.

Use Auto Scaling Group instance maintenance policies and health checks to manage deployment safely.

---

## 12. Step 9: Monitoring and Troubleshooting

Use CloudWatch, EventBridge, and SNS for monitoring and notifications.

Monitor:

- Image Builder pipeline status.
- AMI creation and distribution failures.
- EC2 instance launch failures.
- ASG desired versus actual capacity.
- EC2 status checks.
- Application health.
- CPU, memory, and disk metrics.

### Common failure scenarios

| Problem                      | Possible Cause                     | Action                                   |
| ---------------------------- | ---------------------------------- | ---------------------------------------- |
| AMI build failure            | Component installation failure     | Check Image Builder workflow logs        |
| AMI distribution failure     | KMS or IAM permissions             | Verify permissions and key policies      |
| EC2 launch failure           | Instance quota or capacity issue   | Check service quotas and EC2 capacity    |
| Instances fail health checks | Application or configuration issue | Check system and application logs        |
| SSM unavailable              | IAM role or network issue          | Verify SSM Agent, role, and connectivity |
| Deployment incomplete        | ASG launch failures                | Review ASG activity history              |

---

## 13. Step 10: Golden AMI Version Management and Rollback

Maintain versioned AMIs.

Example:

```text
Golden AMI v1.0.0  --> Current production
Golden AMI v1.0.1  --> New approved release
Golden AMI v1.0.2  --> Next release
```

When a new AMI is approved:

1. Create a new launch template version.
2. Update the ASG to use the new version.
3. Perform a controlled rollout using an Instance Refresh.
4. Monitor instance and application health.
5. Complete deployment after successful validation.

If the new AMI causes issues:

- Stop or cancel the rollout where possible.
- Revert the ASG to the previous launch template version.
- Launch replacement instances using the previous approved AMI.
- Validate application health.

**Important:** Keep previous AMIs and launch template versions until the new release is stable. An ASG rollback does not automatically reverse application or database changes.

---

## 14. Important Production Considerations

- Check EC2 On-Demand quotas in all five Regions before deployment.
- Verify instance type availability and capacity.
- Use multiple Availability Zones.
- Use private subnets where appropriate.
- Use IAM roles instead of hardcoded credentials.
- Encrypt EBS volumes using AWS KMS.
- Use S3 or CloudWatch for centralized logs.
- Apply consistent tags: `Environment`, `Application`, `Owner`, `CostCenter`, `AMI-Version`.
- Use CloudFormation StackSets for multi-Region infrastructure deployment.
- Use staged deployments and health checks.
- Maintain previous approved AMIs for rollback.
- Validate application compatibility before production rollout.

---

## 15. Short Interview Answer

**Question: How would you deploy 500 EC2 instances across five AWS Regions using customized Golden AMIs?**

**Answer:**

I would use AWS EC2 Image Builder to automate Golden AMI creation.

First, I would create reusable Image Builder components for OS patching, package installation, security hardening, and application configuration. I would create the required image recipes and pipelines for the five regional AMIs.

After the image build, I would perform automated validation using Image Builder test components and Systems Manager. I would introduce an approval workflow using EventBridge, Step Functions, and an authorized approval mechanism.

Once approved, I would distribute the AMIs to their target Regions using Image Builder distribution configurations.

Next, I would create regional launch templates referencing the appropriate AMIs and deploy 100 EC2 instances per Region using Auto Scaling Groups.

I would use CloudFormation StackSets for consistent multi-Region infrastructure deployment and CloudWatch, EventBridge, and SNS for monitoring and notifications.

Finally, I would use versioned AMIs and launch template versions to support controlled rollouts and rollback.

This approach provides centralized automation, consistency, security, scalability, and controlled deployment across all five Regions.

---

## 16. Key AWS Services to Remember

| Requirement                   | AWS Service                              |
| ----------------------------- | ---------------------------------------- |
| Golden AMI creation           | EC2 Image Builder                        |
| OS and package configuration  | Image Builder Components                 |
| AMI definition                | Image Recipes                            |
| AMI build automation          | Image Builder Pipelines                  |
| AMI multi-Region distribution | Image Builder Distribution Configuration |
| Image validation              | Image Builder Test Components / SSM      |
| Event-based automation        | EventBridge                              |
| Workflow orchestration        | Step Functions                           |
| Custom automation             | Lambda                                   |
| Multi-Region infrastructure   | CloudFormation StackSets                 |
| EC2 configuration             | Launch Templates                         |
| Mass EC2 deployment           | Auto Scaling Groups                      |
| Monitoring                    | CloudWatch                               |
| Notifications                 | SNS                                      |

**Remember the architecture flow:**

`Image Builder → Components → Recipe → Pipeline → Validate → Approve → Distribute AMI → Launch Template → ASG → 500 EC2 Instances`

#################################################################################################################################

# AWS EC2, Golden AMI, Image Builder & Automation – Scenario-Based Interview Questions

## 1. Automated Monthly Golden AMI Patching

**Scenario:**

Your organization manages 2,000 EC2 instances across multiple AWS Regions. The security team requires monthly OS patching, and all new EC2 instances must be launched using the latest approved patches.

**Question:** How would you automate monthly patching and Golden AMI creation without manually patching individual EC2 instances?

**Answer:**

I would implement an immutable AMI-based patching strategy using AWS EC2 Image Builder.

1. Configure EC2 Image Builder pipelines for each supported OS.
2. Use Image Builder components to install approved OS security patches and required packages.
3. Configure image testing components to validate services, packages, and security configurations.
4. Schedule the pipelines to run monthly.
5. Distribute the approved AMIs to required AWS Regions.
6. Update Launch Template versions with the new AMI IDs.
7. Use Auto Scaling Group Instance Refresh to replace existing instances in controlled batches.
8. Monitor deployment using CloudWatch and Systems Manager.

**Important AWS Services:**

- EC2 Image Builder
- Systems Manager Patch Manager
- EventBridge
- Launch Templates
- Auto Scaling Groups
- CloudWatch

**Key Point:** Existing EC2 instances are not automatically patched simply because a new AMI is created. They must be patched separately or replaced through a controlled deployment strategy.

---

## 2. Golden AMI Build Pipeline Fails

**Scenario:**

Your EC2 Image Builder pipeline fails during the installation of application packages. The pipeline was successful during the previous month, but the latest build is failing.

**Question:** How would you troubleshoot the issue?

**Answer:**

I would troubleshoot the Image Builder workflow systematically.

1. Navigate to EC2 Image Builder → Image pipelines.
2. Select the failed pipeline and inspect the build execution.
3. Identify the failed workflow step and component.
4. Review Image Builder workflow logs in CloudWatch or the configured S3 log destination.
5. Verify package repository connectivity.
6. Check whether the package version or repository URL has changed.
7. Validate IAM permissions and build instance network connectivity.
8. Reproduce the issue in a test build environment.
9. Fix the component and increment its version.
10. Re-run the pipeline and validate the resulting AMI.

**Useful checks on the build instance:**

```bash
cat /etc/os-release
df -h
free -h
systemctl --failed
```

For Ubuntu:

```bash
apt-get update
apt-cache policy nginx
```

For RHEL:

```bash
dnf repolist
dnf check-update
```

**Key Point:** Never promote a failed or unvalidated AMI into production.

---

## 3. Deploy a New AMI Without Application Downtime

**Scenario:**

You have 500 production EC2 instances running behind an Application Load Balancer. A new Golden AMI is available with updated OS patches and application dependencies.

The business requires the deployment without application downtime.

**Question:** How would you replace the existing EC2 instances safely?

**Answer:**

I would use Auto Scaling Group Instance Refresh with health checks and controlled replacement.

1. Create a new Launch Template version referencing the approved AMI.
2. Configure the ASG to use the new Launch Template version.
3. Configure an appropriate minimum healthy percentage and instance warm-up period.
4. Start an Instance Refresh.
5. Allow Auto Scaling to launch replacement instances.
6. Validate EC2 status checks and application health checks.
7. Ensure new instances become healthy behind the ALB.
8. Allow old instances to be terminated according to the refresh strategy.
9. Monitor CloudWatch metrics throughout the deployment.

**Important considerations:**

- Maintain sufficient healthy capacity during replacement.
- Configure ALB health checks correctly.
- Use lifecycle hooks if application draining or custom shutdown operations are required.
- Consider connection draining and application session handling.
- Maintain a rollback plan using the previous Launch Template version.

**Key Point:** Zero downtime depends on application architecture, available capacity, health checks, and graceful traffic draining. Instance Refresh alone does not guarantee zero downtime.

---

## 4. Distribute a Golden AMI Across Multiple AWS Accounts and Regions

**Scenario:**

Your organization has separate AWS accounts for Development, Testing, Staging, and Production. A Golden AMI is created in a central AWS account and must be shared with all other accounts across five Regions.

**Question:** How would you securely distribute the AMI?

**Answer:**

I would use EC2 AMI sharing and automated regional distribution.

1. Create the Golden AMI in the centralized image-building account.
2. Validate and approve the AMI.
3. Configure EC2 Image Builder distribution settings to copy the AMI into the required Regions.
4. Share the resulting regional AMIs with approved AWS account IDs.
5. Configure launch permissions for the target accounts.
6. If the AMI is encrypted, configure the appropriate KMS key permissions and grants.
7. Verify that the target accounts can access and launch the shared AMIs.
8. Use CloudFormation StackSets or deployment automation to provision regional infrastructure.

**Important considerations:**

- AMI sharing does not automatically copy an AMI into another Region.
- AMI IDs are Region-specific.
- Encrypted AMIs require appropriate KMS permissions.
- Use account-level restrictions rather than making AMIs public.
- Maintain AMI versioning and an approval process.

**Key Point:** AMI sharing controls who can access an AMI, while AMI copying makes the AMI available in another Region.

---

## 5. Critical CVE Discovered in Production EC2 Instances

**Scenario:**

A critical Linux vulnerability is discovered. Your organization manages 1,500 EC2 instances across multiple Regions running Amazon Linux, RHEL, and Ubuntu.

The security team requires immediate remediation.

**Question:** How would you identify vulnerable instances and deploy the fix?

**Answer:**

I would use AWS Systems Manager for inventory and remediation, followed by Golden AMI creation for future deployments.

1. Use Systems Manager Inventory to identify OS versions and installed packages.
2. Identify instances running vulnerable package versions.
3. Group instances using tags such as `Environment`, `OS`, and `Application`.
4. Validate the required security updates for each operating system.
5. Update the appropriate patch baselines or package repositories.
6. Use Systems Manager Patch Manager to scan and install approved patches.
7. Patch Development and Staging environments first where practical.
8. Patch Production in controlled batches.
9. Reboot instances when required and validate application health.
10. Create updated Golden AMIs using EC2 Image Builder to ensure future instances contain the security fix.
11. Generate compliance reports and notify application owners.

**Important AWS Services:**

- Systems Manager Inventory
- Systems Manager Patch Manager
- EC2 Image Builder
- EventBridge
- CloudWatch
- SNS

**Key Point:** Patching existing instances and creating updated Golden AMIs are separate activities. Both are necessary for complete remediation.

---

## 6. EC2 Instances Are Being Launched With Outdated AMIs

**Scenario:**

Your organization uses Auto Scaling Groups to launch EC2 instances. However, developers are still launching instances using outdated AMI IDs.

This creates inconsistent OS versions and security vulnerabilities.

**Question:** How would you enforce the use of approved Golden AMIs?

**Answer:**

I would implement centralized AMI governance.

1. Maintain approved Golden AMIs using EC2 Image Builder.
2. Store approved AMI IDs and versions in Systems Manager Parameter Store or another controlled configuration repository.
3. Update Launch Templates with approved AMI IDs.
4. Restrict IAM permissions to prevent unauthorized AMI creation or sharing.
5. Use AWS Organizations SCPs and IAM policies where supported to restrict unapproved launch operations.
6. Use AWS Config custom rules or other compliance automation to identify instances launched from unapproved AMIs.
7. Notify owners and remediate non-compliant instances.
8. Integrate the approved AMI selection into Terraform or CloudFormation deployment pipelines.

**Key Point:** Do not rely only on documentation or manual processes. Enforce approved AMI usage through IAM controls, deployment templates, and continuous compliance checks.

---

## 7. EC2 Deployment Fails Due to Regional Service Quotas

**Scenario:**

You are deploying 500 EC2 instances across five AWS Regions. Deployment succeeds in three Regions but fails in the remaining two because of EC2 service quota limits.

**Question:** How would you troubleshoot and prevent this issue?

**Answer:**

I would check regional service quotas and instance capacity before deployment.

1. Navigate to AWS Service Quotas.
2. Select Amazon EC2.
3. Review the On-Demand Instance quotas for the required instance families.
4. Check current usage and available quota in each Region.
5. Submit quota increase requests before deployment.
6. Verify instance type availability in the required Availability Zones.
7. Check for EC2 insufficient capacity errors.
8. Consider alternative instance types or Availability Zones if the business requirements permit.
9. Deploy in controlled batches.
10. Monitor ASG activity history and CloudWatch alarms.

**Important distinction:**

| Issue | Meaning |
|---|---|
| Service quota exceeded | Account-level usage limit reached |
| InsufficientInstanceCapacity | AWS cannot currently provide the requested capacity in that location |
| Unsupported instance type | Instance type unavailable or unsupported in the selected configuration |

**Key Point:** Service quota increases do not guarantee physical EC2 capacity. Both quota and capacity must be checked.

---

## 8. New Golden AMI Causes Application Failure

**Scenario:**

A new Golden AMI is created with updated OS packages and security patches. After deployment, the application starts failing because one of its dependencies is incompatible with the updated package version.

**Question:** How would you troubleshoot and roll back?

**Answer:**

I would stop the rollout, identify the dependency issue, and restore the previous approved AMI.

1. Check CloudWatch application logs and EC2 system logs.
2. Verify application service status.
3. Compare package versions between the old and new AMIs.
4. Identify the incompatible dependency.
5. Stop or cancel the ASG Instance Refresh where possible.
6. Revert the ASG to the previous Launch Template version.
7. Replace unhealthy instances using the previous approved AMI.
8. Validate application functionality.
9. Correct the Image Builder component or recipe.
10. Build and test a new AMI before attempting another production rollout.

**Useful Linux commands:**

```bash
systemctl --failed
systemctl status application.service
journalctl -u application.service -n 100
rpm -qa --last | head -20
```

For Ubuntu:

```bash
dpkg -l | grep -i application
apt-cache policy package-name
```

**Key Point:** A successful AMI build does not guarantee application compatibility. Include application-level testing in the image approval process.

---

## 9. How Would You Deploy 500 EC2 Instances Without Overloading the Application or Infrastructure?

**Scenario:**

Your organization needs to launch 500 EC2 instances simultaneously. However, the application backend, database, and shared network infrastructure may not be able to handle the sudden increase in traffic.

**Question:** How would you control the deployment?

**Answer:**

I would use staged provisioning and controlled traffic onboarding.

1. Create regional Launch Templates and Auto Scaling Groups.
2. Start with a small deployment batch.
3. Validate EC2 status checks and application health.
4. Gradually increase the desired capacity.
5. Use ASG scaling controls and deployment maintenance policies.
6. Configure ALB health checks to ensure only healthy instances receive traffic.
7. Monitor database connections, CPU, memory, network, and application latency.
8. Use CloudWatch alarms to pause or stop further deployment when thresholds are exceeded.
9. Coordinate with application and database teams before increasing traffic.

**Example deployment strategy:**

| Deployment Stage | EC2 Instances | Total Deployed |
|---|---:|---:|
| Batch 1 | 20 | 20 |
| Batch 2 | 30 | 50 |
| Batch 3 | 50 | 100 |
| Batch 4 | 100 | 200 |
| Batch 5 | 150 | 350 |
| Batch 6 | 150 | 500 |

**Key Point:** EC2 provisioning capacity and application traffic capacity are different. Successfully launching 500 instances does not mean the application can safely handle 500 instances.

---

## 10. How Would You Identify and Remove Unused or Outdated AMIs?

**Scenario:**

Your organization has been creating Golden AMIs every month across multiple Regions. After two years, thousands of AMIs and associated EBS snapshots are present, increasing storage costs and making AMI management difficult.

**Question:** How would you automate AMI lifecycle management?

**Answer:**

I would implement an AMI retention and cleanup strategy.

1. Inventory AMIs across all accounts and Regions.
2. Identify AMIs based on creation date, version, environment, and ownership tags.
3. Identify the latest approved AMIs.
4. Identify AMIs currently referenced by Launch Templates and Auto Scaling Groups.
5. Define a retention policy, for example, retain the latest five approved versions.
6. Mark outdated AMIs for cleanup.
7. Verify that no production workload depends on the AMIs.
8. Deregister only approved outdated AMIs.
9. Delete associated EBS snapshots only after confirming they are not required by other AMIs or recovery processes.
10. Automate the lifecycle process using Lambda, EventBridge, and scheduled workflows.

**Important considerations:**

- Do not delete AMIs currently used by active deployment configurations.
- Deregistering an AMI does not automatically delete its backing EBS snapshots.
- Maintain recovery copies according to business retention policies.
- Consider AMI Recycle Bin where applicable.

**Key Point:** AMI cleanup must include dependency checks. Never delete snapshots simply because their associated AMI is old.

---

## 11. Quick Revision: AWS Services and Their Responsibilities

| Requirement | AWS Service |
|---|---|
| Automated Golden AMI creation | EC2 Image Builder |
| OS patching | Systems Manager Patch Manager |
| Configuration management | Systems Manager / Ansible |
| Image validation | Image Builder Test Components |
| AMI sharing | EC2 AMI launch permissions |
| Multi-Region AMI copying | Image Builder Distribution Configuration |
| Deployment orchestration | Step Functions |
| Event-based triggers | EventBridge |
| Custom automation | Lambda |
| Infrastructure deployment | CloudFormation StackSets |
| EC2 configuration | Launch Templates |
| Mass EC2 provisioning | Auto Scaling Groups |
| Rolling replacement | ASG Instance Refresh |
| Compliance monitoring | AWS Config / Systems Manager |
| Monitoring and alarms | CloudWatch |
| Notifications | SNS |
| AMI version management | EC2 Image Builder |
| AMI cleanup | Lambda / EventBridge |

## 12. Important Interview Concepts

1. **Golden AMI:** A standardized, preconfigured machine image approved for production use.
2. **Immutable Infrastructure:** Replace instances with updated images instead of manually modifying production instances.
3. **Image Builder Component:** Defines installation, configuration, and validation steps.
4. **Image Recipe:** Defines the base image and components used to build an AMI.
5. **Image Pipeline:** Automates the AMI creation process.
6. **AMI Distribution:** Copies AMIs to other Regions and optionally configures sharing.
7. **Launch Template:** Defines how EC2 instances should be launched.
8. **Auto Scaling Group:** Maintains the required number of EC2 instances.
9. **Instance Refresh:** Replaces existing ASG instances using updated launch configuration.
10. **Rollback:** Revert to a previously approved AMI and Launch Template version.

**Interview preparation tip:** Be prepared to explain not only which AWS service you would use, but also how you would troubleshoot failures, control deployment risk, validate application health, and recover from unsuccessful production deployments.
