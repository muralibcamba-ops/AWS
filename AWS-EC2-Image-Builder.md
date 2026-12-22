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
