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
