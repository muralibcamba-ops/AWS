# AWS Systems Manager (SSM)
## Beginner Configuration Guide and Real-World Scenario-Based Interview Questions

**Audience:** AWS Systems Engineer, Cloud Administrator, Infrastructure Engineer, DevOps Engineer  
**Level:** Beginner setup to experienced production operations  
**Focus:** EC2 fleets, Linux and Windows, hybrid servers, patching, configuration management, secure access, automation, and troubleshooting.

---

## Table of Contents

1. [What is AWS Systems Manager?](#1-what-is-aws-systems-manager)
2. [Core SSM components](#2-core-ssm-components)
   - [SSM Documents: purpose, types, and example](#21-ssm-documents-purpose-types-and-example)
3. [How SSM works](#3-how-ssm-works)
4. [Beginner setup: configure SSM on an EC2 instance](#4-beginner-setup-configure-ssm-on-an-ec2-instance)
5. [Configure Session Manager](#5-configure-session-manager)
6. [Configure Run Command](#6-configure-run-command)
7. [Configure Patch Manager for a mixed-OS fleet](#7-configure-patch-manager-for-a-mixed-os-fleet)
8. [Configure State Manager and Inventory](#8-configure-state-manager-and-inventory)
9. [Configure Automation and Maintenance Windows](#9-configure-automation-and-maintenance-windows)
10. [Private subnet and VPC endpoint configuration](#10-private-subnet-and-vpc-endpoint-configuration)
11. [Hybrid and on-premises server management](#11-hybrid-and-on-premises-server-management)
12. [Troubleshooting managed nodes](#12-troubleshooting-managed-nodes)
13. [Real-world scenario-based interview questions and answers](#13-real-world-scenario-based-interview-questions-and-answers)
14. [Useful SSM documents and commands](#14-useful-ssm-documents-and-commands)
15. [Security and production best practices](#15-security-and-production-best-practices)
16. [Quick comparison and interview revision](#16-quick-comparison-and-interview-revision)
17. [Official AWS documentation](#17-official-aws-documentation)
18. [Default Host Management Configuration (DHMC)](#18-default-host-management-configuration-dhmc)
19. [Final revision checklist](#19-final-revision-checklist)

---

## 1. What is AWS Systems Manager?

AWS Systems Manager (SSM) is an AWS operations service for centrally viewing, managing, automating, and troubleshooting managed nodes. Managed nodes include supported EC2 instances and supported servers or virtual machines in hybrid and multicloud environments.

It helps administrators manage servers without having to connect manually to every machine using SSH or RDP.

### Common use cases

- Connect to Linux and Windows instances using Session Manager.
- Execute shell commands and PowerShell scripts remotely using Run Command.
- Scan and install operating-system patches using Patch Manager.
- Maintain desired server configuration using State Manager.
- Collect software and operating-system details using Inventory.
- Automate multi-step operational tasks using Automation runbooks.
- Store configuration values and encrypted parameters using Parameter Store.
- Schedule operational tasks using Maintenance Windows.
- View and administer managed nodes using Fleet Manager.
- Distribute approved software packages using Distributor.

### Interview one-liner

> AWS Systems Manager is a centralized operations service that lets me securely manage EC2 and supported hybrid servers, run commands, patch operating systems, collect inventory, maintain configurations, and automate repetitive tasks at scale.

---

## 2. Core SSM components

| Component | What it does | Example |
|---|---|---|
| **Session Manager** | Interactive shell or PowerShell access without inbound SSH/RDP | Connect to a private EC2 instance without a bastion host |
| **Run Command** | Runs commands or scripts remotely on one or many nodes | Check disk usage or restart a service across a fleet |
| **Patch Manager** | Scans and installs approved OS patches | Monthly security patching |
| **State Manager** | Maintains a desired configuration through associations | Ensure a required agent or configuration is installed |
| **Automation** | Runs multi-step operational runbooks | Create an AMI, remediate an issue, or perform a controlled restart |
| **Inventory** | Collects software and configuration metadata | Identify servers running an outdated package |
| **Parameter Store** | Stores configuration values and SecureString parameters | Store an encrypted application setting |
| **Maintenance Windows** | Schedules operational tasks | Run patching during an approved maintenance period |
| **Fleet Manager** | Provides a centralized server-management view | Review managed-node details and perform supported tasks |
| **Distributor** | Packages and distributes software | Distribute an approved monitoring agent |
| **Quick Setup** | Helps configure common Systems Manager capabilities at scale | Configure host management or patch policies across accounts |

### Important distinctions

- **Run Command** is commonly used for on-demand command execution.
- **State Manager** maintains a desired configuration through associations and can reapply it on a schedule.
- **Automation** coordinates multi-step workflows and AWS API actions.
- **Maintenance Windows** provide scheduling and controls for operational tasks.
- **Patch Manager** scans and installs patches according to a patch baseline or patch policy.
- **Inventory** reports what is installed or configured; it does not, by itself, enforce the desired configuration.

### 2.1 SSM Documents: purpose, types, and example

**In simple words:** An SSM Document is a reusable YAML or JSON template that tells AWS Systems Manager what actions to perform on a managed node or AWS resource.

Think of an SSM Document as an **instruction file or runbook**. Instead of typing the same commands manually every time, you define the steps once and reuse the document.

#### Why are SSM Documents used?

- Define the commands, scripts, parameters, and steps Systems Manager should execute.
- Standardize repeatable operational tasks across many EC2 instances.
- Reduce manual work and human error.
- Reuse the same approved procedure for development, test, and production environments.
- Control inputs through parameters, such as a service name, package name, or environment.

#### Where are SSM Documents used?

| Systems Manager feature | How it uses documents | Example |
|---|---|---|
| **Run Command** | Executes a Command-type document on managed nodes | `AWS-RunShellScript` runs Linux shell commands |
| **Automation** | Runs an Automation runbook containing one or more workflow steps | `AWS-RestartEC2Instance` or a custom remediation runbook |
| **State Manager** | Uses a document in an association to maintain a desired state | Ensure an agent or configuration is installed |
| **Patch Manager** | Uses patch-related documents as part of patch scanning and installation workflows | `AWS-RunPatchBaseline` |
| **Distributor** | Uses package documents/workflows to install or update software packages | Distribute an approved software package |

**Important:** These features use documents in different ways. For example, Run Command commonly executes a Command document on a node, while Automation runs an Automation runbook. Patch Manager and Distributor provide their own managed workflows and document integrations.

#### AWS-provided documents and custom documents

AWS provides pre-built documents for common tasks. Examples include:

| Document name | Purpose |
|---|---|
| `AWS-RunShellScript` | Run shell commands on Linux managed nodes |
| `AWS-RunPowerShellScript` | Run PowerShell commands on Windows managed nodes |
| `AWS-RunPatchBaseline` | Scan or install patches using Patch Manager |
| `AWS-ConfigureAWSPackage` | Install, uninstall, or update a package using Distributor |

You can also create your own custom SSM Documents in YAML or JSON to meet your organization's operational requirements.

#### Document types – know the difference

| Document type | Main purpose | Typical use |
|---|---|---|
| **Command** | Run commands or scripts on managed nodes | Install a package, check disk space, restart a service |
| **Automation** | Orchestrate multi-step workflows, including AWS API operations | Create an AMI, stop/start an instance, perform remediation |
| **Policy** | Define policy-oriented behavior for supported Systems Manager capabilities | Policy-based configuration |
| **Session** | Define configuration for session-related behavior | Session Manager preferences and controls |

For most day-to-day server administration interviews, focus especially on **Command** and **Automation** documents.

#### Example: custom Command document to install and start Nginx

This example uses YAML and the `aws:runShellScript` plugin. It is intended for **Amazon Linux 2023**, which uses `dnf` for package management.

```yaml
schemaVersion: '2.2'
description: Install and start the Nginx web server on Amazon Linux 2023

parameters:
  port:
    type: String
    default: "80"
    description: Port to use when configuring the Nginx web server

mainSteps:
  - action: aws:runShellScript
    name: InstallAndStartNginx
    inputs:
      runCommand:
        - "sudo dnf install -y nginx"
        - "sudo systemctl enable nginx"
        - "sudo systemctl start nginx"
        - "sudo systemctl is-active nginx"
        - "echo 'Nginx installation and start completed successfully'"
```

**Note about the example:** The `port` parameter is included to demonstrate document parameters, but this simple example does not yet use it to change Nginx's listening port. The default Nginx configuration normally listens on port 80. If you need a configurable listening port, add a separate configuration step that safely updates the Nginx server block and validates the configuration before restarting the service.

For Amazon Linux 2 or another supported distribution, package installation commands may differ. For example, some systems use `yum`; do not assume one package manager works on every Linux distribution.

#### How to create and run a custom SSM Document

**Option 1 – AWS Console**

1. Open **Systems Manager → Documents**.
2. Choose **Create document**.
3. Select the appropriate document type, such as **Command or Session** for a command document.
4. Enter a document name, such as `Install-Nginx`.
5. Paste the YAML or JSON content.
6. Create the document.
7. Open **Run Command**, select the custom document, choose the target managed nodes, and execute it.
8. Review the command status and output.

**Option 2 – AWS CLI**

Save the YAML example as `install-nginx.yaml`, then create the document:

```bash
aws ssm create-document \
  --name "Install-Nginx" \
  --document-type "Command" \
  --document-format YAML \
  --content file://install-nginx.yaml
```

Execute it against a managed EC2 instance:

```bash
aws ssm send-command \
  --instance-ids "i-0123456789abcdef0" \
  --document-name "Install-Nginx" \
  --parameters '{"port":["80"]}'
```

Check the result:

```bash
aws ssm list-command-invocations \
  --command-id "<command-id>" \
  --details
```

Replace the example instance ID and command ID with your actual values. The caller needs the relevant Systems Manager IAM permissions, and the target must be a managed node that is Online.

#### Important production points

- Use clear document names and descriptions so administrators understand the purpose.
- Use parameters instead of hardcoding values that change between environments.
- Test custom documents on a non-production instance before fleet-wide execution.
- Use least-privilege IAM permissions to control who can create, update, share, and execute documents.
- Review document versions and use a controlled approval process for production changes.
- Make scripts safe to rerun where possible (idempotent).
- Use timeouts, error handling, and validation steps for critical operations.
- Avoid placing passwords, access keys, or other secrets directly in document content. Retrieve secrets securely using an approved mechanism such as Parameter Store or Secrets Manager.
- Target instances carefully using tags and controlled rollout limits; do not run an untested document against the entire fleet.

#### Interview questions and short answers

**Q: What is an SSM Document?**

**Answer:** An SSM Document is a reusable YAML or JSON template that defines the actions Systems Manager should perform. It can contain parameters, steps, plugins, and commands.

**Q: What is the difference between an AWS-provided document and a custom document?**

**Answer:** AWS-provided documents are ready-made for common tasks, such as `AWS-RunShellScript`. A custom document is created by an administrator to implement an organization's own operational procedure.

**Q: What is the difference between a Command document and an Automation runbook?**

**Answer:** A Command document generally runs commands or scripts on managed nodes. An Automation runbook coordinates multiple steps and can perform AWS resource operations as part of a workflow.

**Q: Can one SSM Document be reused across multiple EC2 instances?**

**Answer:** Yes. A document can be executed against one or many eligible managed nodes, subject to targeting, permissions, concurrency, and error-threshold settings.

---

---

## 3. How SSM works

At a high level:

1. An administrator signs in to AWS and is authorized to use the required Systems Manager operation.
2. The target server runs the **SSM Agent**.
3. The target has an IAM instance profile or hybrid managed-node credentials with the required permissions.
4. The agent establishes outbound HTTPS communication to the Systems Manager service endpoints.
5. Systems Manager identifies the machine as a managed node.
6. The administrator uses Session Manager, Run Command, Patch Manager, State Manager, or another capability.
7. Execution status and output are available in Systems Manager; optional logs can be sent to Amazon S3 or CloudWatch Logs.

**Key point:** SSM Agent initiates communication outward. You normally do not need to open inbound SSH port 22 or RDP port 3389 solely for Systems Manager management.

### Basic architecture

```text
Administrator
     |
     | AWS Console / CLI
     v
IAM permissions
     |
     v
AWS Systems Manager
     |
     | Commands / sessions / associations
     v
SSM Agent on managed node
     |
     | Outbound HTTPS (TCP 443)
     v
SSM service endpoints
```

For private subnets, the service endpoints can be reached through VPC interface endpoints or another approved outbound network path.

---

## 4. Beginner setup: configure SSM on an EC2 instance

This is a straightforward lab to make one EC2 instance appear as a managed node.

### Prerequisites

- An AWS account and permission to create or update IAM roles and EC2 instances.
- An EC2 instance running a supported operating system.
- SSM Agent installed and running.
- An IAM instance profile attached to the EC2 instance.
- Outbound HTTPS connectivity to the required Systems Manager endpoints.
- An administrator identity with permission to view managed nodes and perform the intended SSM actions.

Many AWS-provided AMIs include SSM Agent, but do not assume it is installed or current on every custom or third-party AMI. Verify it.

### Step 1: Create an IAM role for EC2

1. Open **IAM → Roles → Create role**.
2. Select **AWS service** as the trusted entity.
3. Select **EC2** as the use case.
4. Attach the AWS managed policy:

   `AmazonSSMManagedInstanceCore`

5. Give the role a clear name, for example:

   `EC2-SSM-ManagedNode-Role`

6. Create the role.

This policy provides the core permissions the SSM Agent needs to register and communicate with Systems Manager. In production, review the policy and use an appropriately scoped custom policy if your security standards require it.

### Step 2: Attach the IAM role to the EC2 instance

For an existing instance:

1. Open **EC2 → Instances**.
2. Select the target instance.
3. Choose **Actions → Security → Modify IAM role**.
4. Select `EC2-SSM-ManagedNode-Role`.
5. Save the change.

For a new instance, select the IAM instance profile during launch.

**Important:** The role must be attached as an EC2 instance profile. Creating the role alone does not give the instance the permissions.

### Step 3: Verify or install SSM Agent

Check the SSM Agent status.

**Amazon Linux / RHEL-family Linux example:**

```bash
sudo systemctl status amazon-ssm-agent
sudo systemctl enable amazon-ssm-agent
sudo systemctl restart amazon-ssm-agent
```

**Ubuntu example:**

```bash
sudo systemctl status snap.amazon-ssm-agent.amazon-ssm-agent.service
sudo snap services amazon-ssm-agent
```

The exact service name and installation method can differ by operating system and package type. Follow the AWS installation instructions for the specific OS and version.

**Windows PowerShell example:**

```powershell
Get-Service AmazonSSMAgent
Start-Service AmazonSSMAgent
Set-Service AmazonSSMAgent -StartupType Automatic
```

If the agent is missing or outdated, install or update it using the official AWS instructions for that operating system.

### Step 4: Confirm network connectivity

The instance must be able to reach the Systems Manager endpoints over outbound TCP 443.

For an instance with internet egress, this may be through a NAT gateway or another approved egress path. For an isolated private subnet, configure the required VPC interface endpoints.

Check:

- Security group egress permits TCP 443.
- Network ACLs permit the connection and return traffic.
- Route tables provide a path to the endpoints.
- DNS resolution works.
- Proxy settings, if used, do not block the agent.
- VPC endpoint security groups allow inbound TCP 443 from the managed node subnet or security group.

Do not open inbound SSH/RDP as a workaround for a missing SSM network path.

### Step 5: Verify the managed node

1. Open **AWS Systems Manager → Fleet Manager** or **Managed nodes**.
2. Locate the instance.
3. Confirm that it appears and its ping/status is **Online**.
4. Check the instance ID, platform, and agent version where displayed.

You can also use the AWS CLI:

```bash
aws ssm describe-instance-information \
  --filters Key=InstanceIds,Values=i-0123456789abcdef0
```

Replace the example instance ID with your real instance ID.

### Step 6: Test Run Command

1. Open **Systems Manager → Run Command**.
2. Select **Run command**.
3. Choose a suitable document, such as `AWS-RunShellScript` for Linux or `AWS-RunPowerShellScript` for Windows.
4. Select the managed node.
5. Enter a harmless test command.

Linux:

```bash
hostname
uptime
df -h
```

Windows:

```powershell
hostname
Get-Date
Get-Volume
```

6. Run the command.
7. Review the command status and output.

### Step 7: Test Session Manager

1. Open **Systems Manager → Session Manager**.
2. Choose **Start session**.
3. Select the online managed node.
4. Start the session and run a basic command.
5. End the session when finished.

You also need suitable **operator-side IAM permissions** to start and manage sessions. The instance role and the human operator's IAM permissions are separate permission checks.

### Beginner setup checklist

- [ ] SSM Agent installed and running.
- [ ] EC2 instance profile attached.
- [ ] Instance role has required SSM permissions.
- [ ] Outbound HTTPS connectivity to SSM endpoints works.
- [ ] Node appears as Online in Systems Manager.
- [ ] Run Command test succeeds.
- [ ] Session Manager test succeeds, if enabled.
- [ ] Operator IAM permissions are scoped correctly.

---

## 5. Configure Session Manager

Session Manager provides interactive access to managed nodes without requiring inbound SSH or RDP.

### Basic configuration

1. Confirm the managed node is Online.
2. Confirm the operator has permission to start a session.
3. Open **Systems Manager → Session Manager**.
4. Configure session preferences as required by your organization.
5. Optionally configure session logging to CloudWatch Logs or S3.
6. Optionally configure KMS encryption for session data.
7. Start a test session and verify that logs are captured as expected.

### Why use Session Manager?

- Avoid exposing SSH/RDP to the internet.
- Reduce the need to distribute and manage SSH private keys.
- Access private-subnet instances through the Systems Manager control path.
- Apply IAM-based access control.
- Record session activity when session logging is configured.

### Important logging limitation

Session Manager session logging does not capture every type of session equally. For example, logging of streamed session data depends on the session type and configuration; port-forwarding and SSH-over-Session-Manager sessions do not provide the same command-content logging as a standard interactive shell. Use appropriate host-level audit logging as a complementary control.

---

## 6. Configure Run Command

Run Command executes commands or scripts on one or more managed nodes without an interactive login.

### Procedure

1. Open **Systems Manager → Run Command**.
2. Select **Run command**.
3. Select the appropriate document:
   - `AWS-RunShellScript` for Linux.
   - `AWS-RunPowerShellScript` for Windows.
4. Select targets by instance ID, tags, or resource groups where supported.
5. Enter the command or script.
6. Configure concurrency and error thresholds for larger fleets.
7. Configure S3 or CloudWatch Logs output if required.
8. Run the command.
9. Review per-node status and output.

### Example: check Linux disk usage

```bash
hostname
df -h
df -i
free -m
uptime
```

### Example: check Windows disk and services

```powershell
Get-Volume
Get-Service | Where-Object {$_.Status -eq "Stopped"}
Get-Date
```

### Production considerations

- Target using meaningful tags such as `Environment`, `Application`, and `PatchGroup`.
- Test scripts on a small group before broad rollout.
- Set concurrency and error thresholds to limit blast radius.
- Make scripts safe to rerun where possible.
- Avoid passing passwords or secrets as plain-text command parameters.
- Send command output to a protected logging destination.
- Use approvals or change-management controls for disruptive commands.

---

## 7. Configure Patch Manager for a mixed-OS fleet

Patch Manager automates patch scanning and installation for supported operating systems. It is suitable for large fleets containing different Linux distributions and Windows Server versions, provided each OS/version is supported by Systems Manager Patch Manager.

### 7.1 Understand the patching building blocks

| Building block | Purpose |
|---|---|
| **Patch baseline** | Defines which patches are approved or rejected and approval rules |
| **Patch group** | Associates tagged managed nodes with a patch baseline when using patch-group mapping |
| **Patch policy / Quick Setup** | Helps coordinate patching across fleets, accounts, and Regions |
| **Maintenance Window** | Defines when scheduled patch tasks may run |
| **Scan** | Identifies missing patches and reports compliance |
| **Install** | Installs approved patches |
| **Compliance** | Reports whether nodes meet the configured patch requirements |

A patch baseline is OS-specific. Do not assume one baseline or one patch rule is appropriate for every operating system.

### 7.2 Recommended planning for thousands of EC2 instances

Before configuring patching:

1. Inventory all nodes and identify OS family and version.
2. Group servers by environment, application, criticality, and maintenance requirements.
3. Define patch approval policy for each supported OS family.
4. Define reboot behavior and application availability requirements.
5. Test patches in development and pre-production.
6. Schedule production patching in controlled waves.
7. Monitor patch compliance and failed installations.
8. Maintain exceptions with owners and expiry dates.

### 7.3 Step-by-step configuration

#### Step 1: Ensure nodes are managed

Every target node must have:

- SSM Agent installed and healthy.
- Required IAM permissions or hybrid managed-node credentials.
- Network connectivity to Systems Manager.
- A supported operating system and version for the patch operation.

#### Step 2: Define patch groups

Use tags to identify patch groups. Example:

| Tag key | Tag value | Purpose |
|---|---|---|
| `PatchGroup` | `Linux-Dev` | Development Linux servers |
| `PatchGroup` | `Linux-Prod` | Production Linux servers |
| `PatchGroup` | `Windows-Prod` | Production Windows servers |
| `Environment` | `Production` | Environment identification |
| `Application` | `Payments` | Application ownership |

When using traditional patch-group-to-baseline mapping, the tag key must be exactly `Patch Group` or `PatchGroup` as required by the selected workflow, and the tag value must match the patch group name. Follow the current console workflow and AWS documentation for the exact mapping requirement. Do not assign the same node to conflicting patch groups.

#### Step 3: Configure patch baselines

1. Open **Systems Manager → Patch Manager → Patch baselines**.
2. Review the AWS-provided baseline for each supported OS.
3. Create custom baselines if your organization requires specific approval rules.
4. Configure classifications, severity levels, approval delays, and rejected patches as appropriate.
5. Use separate baselines for different OS families and risk profiles.
6. Associate patch groups with the intended baseline if using patch-group mapping.

Do not blindly approve every update immediately in production. Define an approval delay and test critical application compatibility.

#### Step 4: Create a Maintenance Window

1. Open **Systems Manager → Maintenance Windows**.
2. Create a maintenance window.
3. Define schedule, duration, cutoff, and time zone.
4. Register the target nodes using tags or another supported target method.
5. Register the patch task.
6. Configure task role, concurrency, error threshold, and reboot behavior.
7. Review the schedule and target count before enabling production execution.

#### Step 5: Choose Scan or Scan and Install

- **Scan only:** Detect missing patches and update compliance information without installing patches.
- **Scan and install:** Install approved patches and report the result.

A common rollout is to scan first, review results, then install during an approved maintenance window.

#### Step 6: Review compliance

1. Open **Systems Manager → Compliance** or Patch Manager compliance reporting.
2. Review compliant and non-compliant nodes.
3. Investigate failed, missing, or rejected patches.
4. Check reboot requirements and installation logs.
5. Re-run a scan after remediation.
6. Record exceptions and remediation owners.

### 7.4 Handling different operating systems

| OS family | Operational considerations |
|---|---|
| Amazon Linux | Confirm repository configuration, release support, and patch classifications |
| Red Hat Enterprise Linux | Confirm supported release, subscription/repository access, and approved package policy |
| Ubuntu | Confirm supported release and repository access; validate security and update classifications |
| Windows Server | Define product/classification rules, reboot behavior, and application maintenance coordination |
| Other supported Linux distributions | Confirm the exact OS/version is supported and test baseline behavior before production |

**Important:** Patch support, classifications, and baseline behavior vary by OS and release. Validate the current AWS Systems Manager supported operating systems matrix before deploying a fleet-wide policy. macOS and other platforms have specific support boundaries; do not assume every platform or edge/IoT device is supported by Patch Manager.

### 7.5 Example patch rollout strategy

```text
Inventory and classify fleet
          |
          v
Create OS-specific patch baselines
          |
          v
Scan development fleet
          |
          v
Install in development
          |
          v
Validate application and OS health
          |
          v
Scan / install pre-production
          |
          v
Change approval for production
          |
          v
Production wave 1 (small batch)
          |
          v
Validate health and compliance
          |
          v
Production waves 2, 3, ...
          |
          v
Final compliance report and exceptions
```

---

## 8. Configure State Manager and Inventory

### 8.1 State Manager

State Manager helps maintain a desired configuration on managed nodes through associations.

**Example use cases:**

- Ensure a monitoring agent is installed.
- Keep a configuration file or service setting consistent.
- Run a security configuration script periodically.
- Maintain a required service state.
- Apply a recurring operational command.

### Basic procedure

1. Open **Systems Manager → State Manager**.
2. Create an association.
3. Select an appropriate SSM document.
4. Define parameters.
5. Select targets using tags, instance IDs, or supported target methods.
6. Set the schedule or association frequency.
7. Configure compliance severity where appropriate.
8. Create the association.
9. Review association execution status and compliance.

**Interview distinction:** State Manager is useful for ongoing configuration enforcement; Run Command is useful for one-time or on-demand execution.

### 8.2 Inventory

Inventory collects metadata such as operating-system details, installed applications, network configuration, and other supported inventory types.

**Procedure:**

1. Open **Systems Manager → Inventory**.
2. Configure an Inventory association, commonly through State Manager.
3. Select the inventory types to collect.
4. Target the required nodes.
5. Review collected data and query/filter the inventory.
6. Use the results to identify outdated software or configuration differences.

Inventory provides visibility. Pair it with State Manager, Patch Manager, AWS Config, or another control when you need enforcement or remediation.

---

## 9. Configure Automation and Maintenance Windows

### 9.1 Automation

Automation runs SSM runbooks to perform multi-step operational procedures.

Examples:

- Create an AMI before a maintenance operation.
- Stop or start an EC2 instance under controlled conditions.
- Perform a pre-approved remediation workflow.
- Execute a sequence of AWS API actions and validation steps.

**Basic procedure:**

1. Open **Systems Manager → Automation**.
2. Select a suitable AWS-owned runbook or an approved custom runbook.
3. Review the runbook steps and required permissions.
4. Provide parameters and target resources.
5. Configure execution role and approvals where required.
6. Start the automation.
7. Monitor each step and review outputs.
8. Verify the resulting infrastructure or application state.

Automation can call AWS APIs and can also run commands on managed nodes through supported runbook steps. The automation execution role and the managed node's instance role are different permission contexts.

### 9.2 Maintenance Windows

Maintenance Windows schedule tasks such as patching, Run Command, Automation, and supported tasks during approved periods.

Define:

- Schedule and time zone.
- Duration and cutoff.
- Target selection.
- Task priority.
- Maximum concurrency.
- Error threshold.
- Task execution role.
- Application and business change approvals.

A Maintenance Window is a scheduler and task-control mechanism; it does not replace the patch baseline or the patching policy.

---

## 10. Private subnet and VPC endpoint configuration

An EC2 instance in a private subnet can use Systems Manager without a public IP address if it has a working path to the required Systems Manager endpoints.

### Option A: NAT or approved outbound proxy

The instance sends outbound HTTPS requests through a NAT gateway or approved egress proxy.

### Option B: VPC interface endpoints

For private connectivity, create the required interface VPC endpoints in the Region where the instance is managed. Common endpoints include:

- `com.amazonaws.<region>.ssm`
- `com.amazonaws.<region>.ssmmessages`
- `com.amazonaws.<region>.ec2messages` where required for the Region/agent configuration

The exact endpoint requirements depend on Region, SSM Agent version, and the Systems Manager feature being used. Consult the current AWS endpoint documentation.

### Endpoint configuration checklist

1. Enable VPC DNS support and DNS hostnames as required.
2. Create interface endpoints in suitable subnets.
3. Enable private DNS where appropriate.
4. Attach endpoint security groups that allow inbound TCP 443 from the managed nodes.
5. Ensure node security groups permit outbound TCP 443.
6. Check network ACLs and route/network controls.
7. Add S3 or CloudWatch Logs endpoints if your design needs private access to those services.
8. Verify the agent can reach the endpoints and the node becomes Online.

**Common mistake:** Creating only the `ssm` endpoint and assuming every Systems Manager feature will work. Session Manager and other agent communication paths may also require `ssmmessages`; endpoint needs vary.

---

## 11. Hybrid and on-premises server management

Systems Manager can manage supported on-premises servers and VMs in other environments by registering them as hybrid managed nodes.

### High-level process

1. Confirm the operating system and version are supported for the required SSM features.
2. Create a hybrid activation in Systems Manager.
3. Obtain the activation code and activation ID.
4. Install SSM Agent on the server.
5. Register the server using the activation details.
6. Ensure outbound HTTPS access to the required Systems Manager endpoints.
7. Verify the server appears as a managed node.
8. Apply least-privilege access, tags, patch baselines, and operational policies.

**Security:** Treat activation codes and IDs as sensitive bootstrap credentials. Protect them, limit activation registration permissions, and avoid embedding them in public scripts or logs.

**Important:** Do not describe arbitrary IoT devices as directly supported SSM managed nodes. Systems Manager supports specified server and VM platforms; check the supported operating systems and hybrid activation documentation. Patch Manager support is narrower than the general concept of hybrid connectivity.

---

## 12. Troubleshooting managed nodes

When a node does not appear in Systems Manager or shows Offline, troubleshoot in this order.

### 12.1 First checks

1. Is the EC2 instance running?
2. Is SSM Agent installed?
3. Is the agent service running?
4. Is the correct IAM instance profile attached?
5. Does the role include the required SSM permissions?
6. Can the node resolve and reach the required endpoints over TCP 443?
7. Are security groups, NACLs, DNS, routes, proxy, and endpoint policies correct?
8. Is the OS/version supported?
9. Is the agent current enough for the feature?
10. Are there relevant agent logs or service errors?

### 12.2 Linux commands

```bash
sudo systemctl status amazon-ssm-agent
sudo systemctl restart amazon-ssm-agent
sudo journalctl -u amazon-ssm-agent --since "30 minutes ago"
```

On Ubuntu installations using Snap, service names can differ:

```bash
sudo snap services amazon-ssm-agent
```

Common log location:

```bash
sudo tail -n 200 /var/log/amazon/ssm/amazon-ssm-agent.log
```

### 12.3 Windows PowerShell

```powershell
Get-Service AmazonSSMAgent
Restart-Service AmazonSSMAgent
Get-WinEvent -LogName Application -MaxEvents 100
```

Check the SSM Agent log files under the AWS Systems Manager Agent installation/log directory for the installed version.

### 12.4 Useful AWS CLI commands

Describe managed nodes:

```bash
aws ssm describe-instance-information
```

Send a command:

```bash
aws ssm send-command \
  --instance-ids i-0123456789abcdef0 \
  --document-name "AWS-RunShellScript" \
  --parameters 'commands=["hostname","uptime","df -h"]'
```

Check command invocation:

```bash
aws ssm list-command-invocations \
  --command-id <command-id> \
  --details
```

List patch compliance items:

```bash
aws ssm list-compliance-items \
  --resource-ids i-0123456789abcdef0 \
  --resource-types ManagedInstance
```

Start a session:

```bash
aws ssm start-session \
  --target i-0123456789abcdef0
```

The CLI user or assumed role needs the corresponding IAM permissions. AWS CLI v2 and the Session Manager plugin must be installed and configured for CLI-based sessions.

### 12.5 Common causes and fixes

| Symptom | Likely causes | What to check |
|---|---|---|
| Instance not listed | Agent missing/stopped, wrong role, no network | Agent status, instance profile, endpoint reachability |
| Node is Offline | Agent cannot reach service, proxy/DNS issue, credentials issue | Agent logs, TCP 443, DNS, endpoint SG and policy |
| Run Command fails | Wrong document, permissions, unsupported OS, command error | Invocation details, document parameters, OS logs |
| Session Manager fails | Operator IAM, node role, `ssmmessages` path, session preferences | Both sides' IAM permissions, endpoints, KMS/logging config |
| Patch scan fails | Unsupported OS, repository issue, baseline configuration, agent issue | OS support, package repositories, patch baseline, agent logs |
| Patch install fails | Package conflict, disk space, repository unavailable, reboot issue | OS package manager logs, free space, maintenance task output |
| Command succeeds but no output appears | Output destination or permissions not configured | S3/CloudWatch permissions and output settings |
| Only some fleet nodes fail | OS differences, tags, subnet, agent versions, repository access | Compare failing and successful node configuration |

---

## 13. Real-world scenario-based interview questions and answers

### Scenario 1: You have 1,000 EC2 instances running different operating systems. How would you automate patching?

**Answer:**

I would first inventory the fleet and classify instances by operating system, version, environment, application, and criticality. I would verify that each target OS/version is supported by Patch Manager and that SSM Agent, IAM permissions, and network connectivity are in place.

I would create or review OS-specific patch baselines, then organize targets using tags such as `Environment`, `Application`, and `PatchGroup`. I would scan first, review missing patches, and test installation in development and pre-production. For production, I would schedule Maintenance Windows and patch in controlled waves with concurrency and error thresholds. I would define reboot behavior, validate application health after each wave, review compliance, and track exceptions.

**Follow-up points:**

- Do not use one baseline for every OS family.
- Keep production patch windows aligned with application owners.
- Use patch policies/Quick Setup when centralized multi-account or multi-Region management is needed.
- Confirm repository access for Linux distributions.
- Use staged rollout and a rollback/recovery plan.

### Scenario 2: How would you maintain consistent configuration across 500 EC2 instances?

**Answer:**

I would use Systems Manager State Manager associations to define the desired configuration and target nodes using tags. For example, I could ensure a monitoring agent is installed, a required service is enabled, or a configuration script is applied on a schedule. I would use Inventory to understand the current state, Run Command for controlled one-time actions, and Patch Manager for OS patching. I would monitor association execution and compliance, investigate drift, and keep configuration documents and scripts version-controlled.

### Scenario 3: An EC2 instance is not appearing in Systems Manager. How do you troubleshoot?

**Answer:**

I would check the instance state, then verify that SSM Agent is installed and running. Next, I would confirm that the correct instance profile is attached and includes the required Systems Manager permissions. I would check outbound TCP 443 connectivity to the required service endpoints, including DNS, routes, security group egress, NACLs, proxy configuration, and VPC endpoint security groups. Finally, I would review the SSM Agent logs and confirm that the OS and agent version are supported.

**Likely root causes:** Missing instance profile, stopped agent, missing endpoint connectivity, restrictive endpoint policy, DNS issue, or unsupported OS/version.

### Scenario 4: You need to access an EC2 instance in a private subnet, but SSH and RDP are not allowed. What would you do?

**Answer:**

I would use Session Manager. I would ensure the instance is a managed node, has the required instance profile and SSM Agent, and can reach Systems Manager through VPC interface endpoints or an approved outbound path. I would grant the operator only the required session permissions and configure session logging and KMS encryption according to policy. This avoids opening inbound SSH or RDP ports and reduces dependence on bastion hosts.

### Scenario 5: A Run Command execution failed on 30 out of 200 instances. How would you investigate?

**Answer:**

I would inspect the command ID and per-instance invocation results to identify whether failures share a pattern. I would compare OS versions, agent status, IAM permissions, network paths, document compatibility, and command output. I would check whether the script failed because of permissions, missing packages, disk space, service dependencies, or timeouts. I would correct the root cause, test on a small target group, and rerun only the failed or affected nodes. For future runs, I would use concurrency and error thresholds to limit impact.

### Scenario 6: How would you patch production servers without causing application downtime?

**Answer:**

I would coordinate with application owners and define the maintenance window, availability requirements, and reboot strategy. For a multi-instance application, I would patch in batches while maintaining sufficient healthy capacity behind the load balancer. I would patch a canary or small first wave, validate application health, and continue only if checks pass. I would use Patch Manager with Maintenance Windows, concurrency limits, and error thresholds. For a single-instance or stateful workload, I would require an approved outage or a tested failover/maintenance design rather than assume patching is downtime-free.

### Scenario 7: A patch installation failed on a Linux server. What steps would you take?

**Answer:**

I would review the Patch Manager command output and the operating-system package manager logs. I would check free disk space and inodes, repository connectivity, package locks, dependency conflicts, excluded packages, and the configured patch baseline. I would verify that the distribution and version are supported. After resolving the issue, I would rerun a scan and then install the approved patches. I would document any exception and avoid forcing package changes without understanding the dependency impact.

### Scenario 8: A Windows server requires monthly security updates and a reboot. How would you automate this?

**Answer:**

I would confirm that the Windows Server version is supported and configure an appropriate Windows patch baseline with the required classifications and approval rules. I would tag the server or group it with the correct patch target, then register a Patch Manager task in a Maintenance Window. I would configure reboot behavior, concurrency, and error thresholds. After installation, I would verify patch compliance, pending reboot state, Windows Update and event logs, service health, and application availability.

### Scenario 9: Your EC2 instances are in private subnets with no internet access. Can you still use SSM?

**Answer:**

Yes. I would create the required Systems Manager interface VPC endpoints in the VPC and enable private DNS where appropriate. I would make sure endpoint security groups allow inbound TCP 443 from the managed nodes, and that node security groups allow outbound TCP 443. I would also verify DNS, NACLs, endpoint policies, and any additional endpoints required for features such as S3 or CloudWatch Logs. I would test agent connectivity and confirm the nodes become Online.

### Scenario 10: You need to manage on-premises Linux and Windows servers through Systems Manager. How would you do it?

**Answer:**

I would use Systems Manager hybrid activations. I would confirm OS support, create an activation, install SSM Agent on each server, and register the servers using the activation ID and code. I would secure the activation credentials, provide outbound HTTPS connectivity to Systems Manager endpoints, and verify the servers appear as managed nodes. I would then apply tags, IAM access controls, patch baselines, State Manager associations, and maintenance schedules just as I would for cloud-managed nodes, subject to feature and OS support.

### Scenario 11: An administrator wants to run a script across all production servers. How would you reduce risk?

**Answer:**

I would not immediately target the entire production fleet. I would validate the script, test it in non-production, and use tags to target a canary group first. For the production run, I would configure maximum concurrency and an error threshold, use a least-privilege execution role, capture output in a protected S3 bucket or CloudWatch Logs, and coordinate an approved change window. I would stop or investigate if the failure threshold is reached.

### Scenario 12: How do you ensure that a monitoring agent is installed and running on every EC2 instance?

**Answer:**

I would use State Manager with an approved document or configuration script to install and configure the agent, targeting instances by tags. I would set an appropriate association schedule and monitor association compliance. I would use Inventory or the monitoring platform to verify installation and health. For new instances, I would also add the agent installation to the golden AMI or bootstrap process so the desired state exists from launch.

### Scenario 13: How would you use SSM to remediate a common operational issue automatically?

**Answer:**

I would define a controlled Automation runbook or an EventBridge-triggered workflow. For example, when a known condition is detected, the workflow could validate the target, collect diagnostic information, check preconditions, and restart a specific service through Run Command. I would include least-privilege permissions, idempotency, timeouts, logging, retry limits, and approval gates for high-impact actions. I would verify application health after remediation and prevent repeated remediation loops.

### Scenario 14: A server is marked non-compliant in Systems Manager. What does that mean and what would you do?

**Answer:**

Non-compliance means the resource does not meet a reported compliance requirement, such as a patch baseline or State Manager association expectation. I would identify the compliance type and specific failed item, check the association or patch execution details, and determine whether the cause is a failed operation, unsupported platform, missing patch, or an approved exception. I would remediate the root cause, rerun the relevant operation or scan, and confirm the node reports compliant.

### Scenario 15: How would you securely store application configuration and passwords used by EC2 applications?

**Answer:**

I would use Systems Manager Parameter Store for configuration values and SecureString parameters, or AWS Secrets Manager when secret lifecycle management and rotation features are required. The application would use its EC2 instance role to retrieve only the required parameters. I would encrypt sensitive values with KMS, restrict access by parameter ARN and key policy, avoid exposing values in logs or command output, and audit access. I would never hardcode long-term AWS access keys or passwords in scripts, AMIs, or user data.

### Scenario 16: What is the difference between Run Command and Session Manager? When would you use each?

**Answer:**

Run Command is for executing a defined command or script non-interactively on one or many managed nodes. Session Manager is for an interactive shell or PowerShell session with a managed node. I would use Run Command for repeatable fleet tasks such as checking disk space or restarting a service, and Session Manager for interactive investigation. Both require correct node-side setup and operator-side authorization.

### Scenario 17: What is the difference between State Manager and Automation?

**Answer:**

State Manager is designed to maintain a desired configuration on managed nodes using associations that can run on a schedule. Automation is designed to execute a multi-step runbook to perform an operational workflow, often involving AWS API actions and managed-node operations. I would use State Manager to keep an agent or setting present, and Automation to execute a controlled remediation or infrastructure procedure.

### Scenario 18: How do you handle patching across multiple AWS accounts and Regions?

**Answer:**

I would use an organization-wide governance approach, consistent tags, and centralized patch policy management through Systems Manager capabilities such as Quick Setup where appropriate. I would validate prerequisites and supported OS versions in each account and Region, define account/Region-specific maintenance windows, and use staged rollout rings. I would aggregate compliance reporting and define exception ownership. I would also verify that the execution roles, service access, and network connectivity are available in every target account and Region.

### Scenario 19: Your patching job reports success, but the application is unavailable afterward. What do you do?

**Answer:**

I would treat it as an application incident, not assume that a successful patch task means the application is healthy. I would check instance status, reboot state, service status, application and system logs, load balancer target health, dependencies, and recent package or kernel changes. I would follow the application's recovery plan, which may include restarting services, failing over, restoring from backup, or rolling back through a tested image/recovery process. I would pause subsequent patch waves until the cause is understood.

### Scenario 20: How would you prevent a patch task from affecting the entire fleet at once?

**Answer:**

I would separate the fleet into environment and application groups, use maintenance windows, and set conservative concurrency and error thresholds. I would start with a canary group, validate the result, then expand to larger waves. I would use tags carefully, preview the target count, and require approval for production. I would also maintain sufficient application capacity and a documented recovery path.

### Scenario 21: How do you collect a server's installed software and configuration details centrally?

**Answer:**

I would configure Systems Manager Inventory through an association and target the required managed nodes. I would select the inventory types needed, such as applications and OS information, then query and filter the collected data. I would use the results for software visibility, vulnerability investigation, and asset reporting. If I needed to enforce a configuration, I would combine Inventory with State Manager or another compliance control.

### Scenario 22: How do you audit who accessed a server through Systems Manager?

**Answer:**

I would use CloudTrail to audit Systems Manager API activity, including session start and related control-plane events. I would configure Session Manager preferences to send supported session logs to CloudWatch Logs or S3, with KMS encryption and restricted access. I would also retain host-level operating-system audit logs because not every session type exposes full interactive command content through Session Manager logging. I would define retention and access controls centrally.

### Scenario 23: A developer can see an instance but cannot start a Session Manager session. What do you check?

**Answer:**

I would distinguish visibility permissions from session permissions. The developer may have permission to describe managed nodes but not `ssm:StartSession`, or may lack access to the required session document or target resource. I would check IAM identity policies, permission boundaries, SCPs, session document permissions, resource conditions, and any required KMS permissions. I would also confirm that the target node is Online and correctly configured. I would grant only the minimum access required.

### Scenario 24: How do you ensure SSM command output is retained for audit purposes?

**Answer:**

I would configure Run Command output to a designated S3 bucket or CloudWatch Logs group. I would encrypt the destination, restrict write and read permissions, define retention and lifecycle policies, and centralize logs where required. I would ensure the managed node and execution context can write to the destination and test that output is actually delivered. I would avoid writing secrets to command output.

### Scenario 25: How would you manage an EC2 fleet where some nodes are Online and others are Offline?

**Answer:**

I would compare the working and failing nodes by OS/version, SSM Agent version, IAM instance profile, subnet, security group, DNS, route, VPC endpoints, proxy configuration, and tag/target membership. I would inspect agent logs on an affected node and verify endpoint connectivity. If failures are isolated to one subnet or OS family, I would investigate that common difference first. I would fix the underlying cause and confirm that the affected nodes return to Online before retrying fleet operations.

### Scenario 26: How would you perform a controlled service restart on hundreds of servers?

**Answer:**

I would use Run Command with a script that checks the service and performs a restart only when appropriate. I would target by application and environment tags, test in non-production, and use a canary production group. I would set concurrency and error thresholds, capture output, and validate service health after the restart. If restarting the service can affect traffic, I would coordinate with the load balancer or application deployment strategy so only a safe portion of capacity is unavailable at a time.

### Scenario 27: What is the role of SSM Agent, and what happens if it stops?

**Answer:**

SSM Agent is the software on the managed node that communicates with Systems Manager and performs supported management tasks. If it stops, the node may become Offline and Session Manager, Run Command, patching, and other agent-based operations can fail. I would verify the service, inspect agent logs, restart or update it using an approved recovery path, and check IAM credentials and endpoint connectivity.

### Scenario 28: How would you handle a server that needs a patch but is temporarily excluded from the maintenance window?

**Answer:**

I would document the business or technical reason, identify the risk and owner, and record an exception with an expiry date. I would keep the server visible in compliance reporting and schedule a new patch date. If the patch addresses a critical vulnerability, I would escalate the risk and consider an emergency maintenance window or compensating controls. I would not silently remove the server from the patch target group.

### Scenario 29: How do you make SSM operations safe and repeatable?

**Answer:**

I would use version-controlled scripts and documents, least-privilege roles, clear target tags, precondition checks, idempotent operations, timeouts, retries, and structured output. I would test in lower environments, use concurrency and error thresholds, capture logs, and add approval gates for destructive or high-impact operations. I would verify the end state rather than relying only on a command's exit status.

### Scenario 30: What would you do if a server is not reachable by SSH and is also Offline in SSM?

**Answer:**

I would first check EC2 instance state and EC2 system and instance status checks. Since both access paths are unavailable, I would investigate network reachability, subnet routes, security groups, NACLs, host firewall, boot status, and underlying OS health. I would use approved recovery options such as EC2 Serial Console where supported, system logs, or an offline root-volume recovery procedure. I would not assume SSM can help while the agent has no connectivity or the OS is not functioning.

### Scenario 31: How would you use SSM to support a disaster recovery or recovery runbook?

**Answer:**

I would create and test Automation runbooks for repeatable recovery tasks, such as validating prerequisites, starting instances, applying configuration, and running health checks. I would keep the runbook version-controlled, use a dedicated least-privilege execution role, and include approvals for high-impact actions. I would integrate it with the wider DR plan, including data recovery, DNS, networking, and application dependency validation. SSM automation does not replace backups or application-level DR design.

### Scenario 32: Can Systems Manager patch every operating system and every edge device?

**Answer:**

No. Systems Manager supports defined operating systems and versions, and feature support varies. Patch Manager has its own supported OS matrix and patching limitations. I would verify the exact platform and release in current AWS documentation before designing the policy. I would not assume that an arbitrary IoT device is an SSM managed node; some edge and hybrid servers may be supported, but device support is not universal.

---

## 14. Useful SSM documents and commands

| Document | Typical use |
|---|---|
| `AWS-RunShellScript` | Execute shell commands on Linux |
| `AWS-RunPowerShellScript` | Execute PowerShell commands on Windows |
| `AWS-RunPatchBaseline` | Scan or install patches using the applicable baseline |
| `AWS-UpdateSSMAgent` | Update SSM Agent where supported and permitted |
| `AWS-ConfigureAWSPackage` | Install or manage supported packages through Distributor |
| `AWS-StartSSHSession` | SSH transport through Session Manager when configured; this is not the same as a normal shell session |

### Example: run a shell command

```bash
aws ssm send-command \
  --instance-ids i-0123456789abcdef0 \
  --document-name "AWS-RunShellScript" \
  --parameters 'commands=["hostname","uptime","df -h"]'
```

### Example: start an interactive session

```bash
aws ssm start-session --target i-0123456789abcdef0
```

### Example: list managed nodes

```bash
aws ssm describe-instance-information
```

### Example: check command results

```bash
aws ssm list-command-invocations \
  --command-id <command-id> \
  --details
```

### Example: inspect patch compliance

```bash
aws ssm list-compliance-items \
  --resource-ids i-0123456789abcdef0 \
  --resource-types ManagedInstance
```

Replace placeholders with actual values. Ensure AWS CLI, credentials, Region, and operator permissions are configured. CLI Session Manager use also requires the Session Manager plugin.

---

## 15. Security and production best practices

1. **Use IAM roles, not long-term access keys.** Attach an instance profile to EC2 nodes.
2. **Separate operator permissions from node permissions.** A node role does not automatically authorize a human to start sessions or run commands.
3. **Apply least privilege.** Scope access to specific actions, resources, documents, tags, and environments.
4. **Avoid public SSH/RDP exposure.** Prefer Session Manager where it meets the operational requirement.
5. **Use private connectivity where practical.** VPC endpoints can keep Systems Manager traffic off the public internet.
6. **Encrypt logs and sensitive parameters.** Use KMS and tightly scoped access policies.
7. **Do not expose secrets in commands.** Avoid passwords in scripts, command parameters, shell history, and logs.
8. **Use tags consistently.** Define a tag standard for environment, application, owner, patch group, and criticality.
9. **Test before production.** Use development, pre-production, and canary rollout groups.
10. **Limit blast radius.** Configure Run Command and Maintenance Window concurrency and error thresholds.
11. **Keep the agent current.** Use an approved process to monitor and update SSM Agent.
12. **Monitor compliance.** Review patch and association compliance, and track exceptions with owners and due dates.
13. **Protect runbooks.** Review changes, use version control, and restrict who can create or execute privileged documents.
14. **Log and audit.** Use CloudTrail, Session Manager logging where applicable, and Run Command output logging.
15. **Test recovery.** A successful command or patch job does not prove that the application is healthy.
16. **Validate platform support.** Check the current AWS supported OS/version matrix before onboarding or patching a platform.

---

## 16. Quick comparison and interview revision

### Run Command vs Session Manager vs State Manager vs Automation

| Feature | Main purpose | Example |
|---|---|---|
| Run Command | One-time or on-demand remote command | Check disk usage across 100 servers |
| Session Manager | Interactive remote access | Open a shell on a private EC2 instance |
| State Manager | Maintain desired node configuration | Ensure a service or agent is installed |
| Automation | Multi-step operational workflow | Create an AMI and execute a controlled recovery runbook |
| Patch Manager | OS patch scanning and installation | Apply approved security updates |
| Maintenance Windows | Schedule and control tasks | Run patching on a monthly schedule |
| Inventory | Collect machine metadata | Report installed application versions |

### Patch Manager interview points

- Service: **AWS Systems Manager**
- Feature: **Patch Manager**
- Purpose: Automate patch scanning and installation.
- Patch baseline: Defines approval and rejection rules.
- Patch group: Maps tagged nodes to a baseline in the patch-group workflow.
- Maintenance Window: Defines when tasks can run.
- Scan: Finds missing patches.
- Install: Installs approved patches.
- Compliance: Reports patch state.
- Prerequisites: SSM Agent, permissions, network access, supported OS/version, and working package repositories where applicable.

### Configuration management interview points

- Use **State Manager** for desired-state associations.
- Use **Run Command** for on-demand remote commands.
- Use **Patch Manager** for OS patching.
- Use **Inventory** for visibility into installed software and configuration.
- Use **Automation** for multi-step runbooks.
- Use tags to target environments and applications.
- Monitor association and patch compliance to detect drift or exceptions.

### A strong experienced-candidate answer framework

When answering any SSM scenario, structure your response in this order:

1. **Understand impact:** Which servers, applications, environments, and users are affected?
2. **Check prerequisites:** Agent, IAM, network, OS support, and target selection.
3. **Choose the correct SSM feature:** Session Manager, Run Command, Patch Manager, State Manager, Automation, or Inventory.
4. **Control risk:** Test, canary, maintenance window, concurrency, error threshold, approval, and rollback.
5. **Execute and monitor:** Review per-node status, logs, and compliance.
6. **Validate business health:** Confirm services, application transactions, and monitoring are healthy.
7. **Document:** Record results, exceptions, root cause, and follow-up actions.

---

## 17. Official AWS documentation

Use official documentation to confirm current supported operating systems, agent versions, endpoint requirements, and feature behavior because these can change.

- [AWS Systems Manager User Guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html)
- [Setting up Systems Manager for EC2 instances](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-instance-permissions.html)
- [SSM Agent](https://docs.aws.amazon.com/systems-manager/latest/userguide/ssm-agent.html)
- [Systems Manager supported operating systems](https://docs.aws.amazon.com/systems-manager/latest/userguide/operating-systems-and-machine-types.html)
- [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html)
- [Patch Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-patch.html)
- [Patch baselines](https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-patch-baselines.html)
- [Maintenance Windows](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-maintenance.html)
- [State Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-state.html)
- [Inventory](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-inventory.html)
- [Automation](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-automation.html)
- [VPC endpoints for Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html)
- [Hybrid and multicloud managed nodes](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-managedinstances.html)

---

---

## 18. Default Host Management Configuration (DHMC)

### 18.1 What is DHMC?

**DHMC stands for Default Host Management Configuration.** It is an AWS Systems Manager account-and-Region setting that lets Systems Manager manage eligible EC2 instances without requiring you to create and attach a separate IAM instance profile to every instance.

When DHMC is enabled, Systems Manager uses a designated IAM role to provide the permissions that SSM Agent needs to communicate with Systems Manager. Eligible EC2 instances in that account and Region can become managed nodes automatically.

### 18.1A DHMC – easy notes for quick interview revision

**In simple words:** DHMC lets AWS Systems Manager manage eligible EC2 instances without attaching a separate SSM IAM instance profile to every instance.

| Important point | Easy explanation |
|---|---|
| Why it is used | Avoids manually creating and attaching an SSM instance profile to every EC2 instance. |
| IAM role | Systems Manager uses one centrally configured default EC2 instance management role for eligible instances in that account and Region. |
| Common role name | `AWSSystemsManagerDefaultEC2InstanceManagementRole` (the role name can differ if you configure a custom role). |
| Role attachment | The DHMC role is configured for Systems Manager; you do **not** attach that role as an instance profile to every EC2 instance. |
| Scope | DHMC is configured separately for each AWS account and Region. Enabling it in one Region does not enable it in another. |
| Which instances become managed? | Eligible EC2 instances can register automatically. **It does not mean every EC2 instance becomes managed.** The prerequisites below must be met. |
| SSM features | Once registered and Online, instances can be used with features such as Session Manager, Run Command, Inventory, Patch Manager, and State Manager, subject to each feature's requirements and permissions. |
| Existing instances | Allow up to approximately 30 minutes for existing instances to start using the DHMC role. |
| New instances | They often register within a few minutes after launch when all prerequisites are met, but this is not a guaranteed 1–5-minute SLA. |
| Cost | There is no separate charge simply for enabling the DHMC setting. Charges may still apply to other AWS services or Systems Manager capabilities you use. |
| SSM Agent | SSM Agent must still be installed, supported, and running on the instance. DHMC does not install the agent for you. |

**Remember these four requirements:**

1. **IMDSv2 must be enabled** on the EC2 instance.
2. **SSM Agent version 3.2.582.0 or later** must be installed and running.
3. The configured DHMC role must have the required Systems Manager permissions and trust configuration.
4. The instance must have outbound HTTPS connectivity on **TCP port 443** to the required Systems Manager endpoints.

**Check SSM Agent on Linux:**

```bash
sudo systemctl status amazon-ssm-agent
```

For Ubuntu installations using Snap, the service name can differ:

```bash
sudo snap services amazon-ssm-agent
```

**Check SSM Agent on Windows (PowerShell):**

```powershell
Get-Service AmazonSSMAgent
```

**AMI note:** Many AWS-provided AMIs include SSM Agent. Amazon Linux 2023 AMIs generally include it, but always verify that the agent is installed, running, and sufficiently up to date—especially when using custom or older AMIs.

**Interview answer – short version:**

> Default Host Management Configuration (DHMC) is an account- and Region-level Systems Manager setting. It allows eligible EC2 instances to use a centrally configured IAM role for Systems Manager, so we do not need to attach a separate SSM instance profile to every instance. It requires IMDSv2, a supported SSM Agent version, the correct role permissions, and outbound HTTPS connectivity. It simplifies onboarding, but it does not automatically make every EC2 instance a managed node.

**Important caution:** An existing EC2 instance profile can take precedence if it grants `ssm:UpdateInstanceInformation`. Review the existing profile before changing it, because it may also contain permissions required by the application or other agents.

### 18.2 What problem does DHMC solve?

Without DHMC, administrators commonly need to:

- Create an IAM role with the required Systems Manager permissions.
- Ensure the role has an EC2 instance profile.
- Attach that instance profile to every EC2 instance.
- Correct instances that were launched without the profile or have inconsistent instance-role configuration.
- Maintain the same SSM onboarding approach across multiple launch templates, Auto Scaling groups, and teams.

DHMC simplifies this by centralizing the default EC2 managed-node permissions at the account-and-Region level.

**Example:** An organization launches hundreds of EC2 instances through multiple Auto Scaling groups. Some instances were launched without an SSM instance profile, so they do not register as managed nodes. Instead of manually attaching a profile to each eligible instance, the team enables DHMC for the Region and ensures the instances meet the DHMC prerequisites. The eligible instances can then use the default managed-node role to communicate with Systems Manager.

### 18.3 What DHMC does and does not solve

| DHMC helps solve | DHMC does not solve |
|---|---|
| Per-instance IAM instance-profile onboarding for SSM | Missing or stopped SSM Agent |
| Inconsistent SSM permissions across newly launched EC2 instances | Missing network path to Systems Manager endpoints |
| Making eligible EC2 instances managed nodes using a central default role | Unsupported operating system or old SSM Agent |
| Simplifying Session Manager, Run Command, Inventory, and Patch Manager onboarding | Operator-side IAM permissions to start sessions or run commands |
| Reducing manual role attachment across EC2 fleets | Application connectivity, SSH/RDP, or EC2 Instance Connect problems |

**Important distinction:** DHMC improves EC2-to-Systems-Manager managed-node connectivity. It is not the same as EC2 Instance Connect, and it does not itself create SSH/RDP access or fix application networking.

### 18.4 DHMC prerequisites

Before enabling DHMC, verify:

1. **IMDSv2:** The EC2 instance must use Instance Metadata Service Version 2. DHMC does not support IMDSv1.
2. **SSM Agent version:** SSM Agent version **3.2.582.0 or later** must be installed.
3. **Correct Region:** DHMC must be enabled separately in each AWS Region where you want it to apply.
4. **IAM role:** The configured default EC2 instance management role must have the permissions required by Systems Manager. AWS recommends the role and policy created for DHMC, including `AmazonSSMManagedEC2InstanceDefaultPolicy` as applicable.
5. **Network connectivity:** The instance must still reach the required Systems Manager service endpoints over outbound HTTPS (TCP 443), through NAT/proxy or VPC interface endpoints.
6. **Administrator permissions:** The administrator configuring DHMC needs the required Systems Manager service-setting permissions and `iam:PassRole` permission for the role being configured.

AWS documentation: [DHMC prerequisites and activation](https://docs.aws.amazon.com/systems-manager/latest/userguide/fleet-manager-default-host-management-configuration.html).

### 18.5 How to enable DHMC from the AWS Console

1. Sign in to the AWS account with an administrator role that is authorized to configure Systems Manager and pass the selected IAM role.
2. Select the AWS Region where you want to enable DHMC.
3. Open **AWS Systems Manager → Fleet Manager**.
4. Open **Account management**.
5. Choose **Configure Default Host Management Configuration**.
6. Enable **Default Host Management Configuration**.
7. Select the recommended default EC2 instance management role, or an appropriately configured custom role.
8. Choose **Configure** to save the setting.
9. Repeat the process in every Region where you want DHMC enabled.
10. Allow time for instances to begin using the configured role. AWS notes that this can take up to approximately 30 minutes.
11. Verify eligible EC2 instances appear as Online under Systems Manager **Managed nodes** or **Fleet Manager**.

The console wording can change. Follow the current AWS documentation if the navigation labels differ.

### 18.6 Important IAM interaction: existing instance profiles

This is a key troubleshooting point.

SSM Agent attempts to use permissions from an attached EC2 instance profile before using DHMC credentials. If an existing instance profile grants `ssm:UpdateInstanceInformation`, the agent may continue using the instance-profile permissions instead of the DHMC role.

If your intention is to use DHMC for an instance that already has an instance profile:

- Review the policies attached to that profile.
- Remove permissions that allow `ssm:UpdateInstanceInformation` if appropriate for your design.
- Do not remove application permissions or other required workload permissions without assessing their impact.
- Re-test the instance and verify which credential path is being used.

Do not blindly remove an instance profile from a production EC2 instance. It may also provide permissions needed by the application, backup agents, monitoring tools, or other workloads.

### 18.7 DHMC troubleshooting checklist

If an EC2 instance does not become a managed node after DHMC is enabled, check:

- Is DHMC enabled in the same account and Region as the EC2 instance?
- Is the instance using IMDSv2?
- Is SSM Agent version 3.2.582.0 or later installed and running?
- Does the configured DHMC role have the required Systems Manager permissions and trust relationship?
- Does the EC2 instance have outbound TCP 443 connectivity to the required Systems Manager endpoints?
- Are DNS, route tables, security groups, NACLs, endpoint security groups, and endpoint policies correct?
- Does an attached instance profile grant `ssm:UpdateInstanceInformation`, causing the agent to prefer that role?
- Has sufficient time elapsed for the instance to use the DHMC role?
- Have local SSM registration files under `/var/lib/amazon/ssm` (Linux) or `C:\ProgramData\Amazon` (Windows) been deleted or corrupted? Do not delete these files as a routine troubleshooting step; AWS notes that removing them can prevent DHMC credential acquisition.

For additional checks, see [Troubleshooting managed node availability](https://docs.aws.amazon.com/systems-manager/latest/userguide/fleet-manager-troubleshooting-managed-nodes.html).

### 18.8 Scenario-based interview questions

#### Scenario 1: You have 500 EC2 instances across multiple Auto Scaling groups. Some instances do not have an IAM instance profile, so they are not appearing in Systems Manager. How would you solve this?

**Answer:**

I would first confirm whether the instances are intended to be managed by Systems Manager and check the SSM Agent version, IMDS configuration, and network connectivity. If the fleet meets the prerequisites, I would evaluate **Default Host Management Configuration (DHMC)**.

I would enable DHMC in each required AWS Region, select the recommended default EC2 instance management role, and confirm that the role has the required Systems Manager permissions. I would ensure the instances use IMDSv2 and SSM Agent version 3.2.582.0 or later. I would also confirm outbound TCP 443 connectivity to the Systems Manager endpoints.

After enabling DHMC, I would allow time for the instances to adopt the role, then verify their status in Fleet Manager. I would test Session Manager and Run Command on a small group before considering the onboarding complete.

**Follow-up points:**

- DHMC is configured per account and Region.
- It removes the need for a dedicated SSM instance profile on each eligible EC2 instance.
- It does not eliminate SSM Agent, IMDSv2, IAM, or network prerequisites.
- Existing instance profiles can take precedence if they allow `ssm:UpdateInstanceInformation`.

#### Scenario 2: DHMC is enabled, but some EC2 instances are still Offline in Systems Manager. What would you investigate?

**Answer:**

I would not assume that enabling DHMC fixes every connectivity issue. I would compare an Online instance with an Offline instance and investigate the following:

1. Confirm DHMC is enabled in the instance's account and Region.
2. Verify IMDSv2 is enabled and SSM Agent is version 3.2.582.0 or later.
3. Check that the SSM Agent service is running and review its logs.
4. Verify the configured DHMC role has the required permissions and trust relationship.
5. Check whether an attached instance profile allows `ssm:UpdateInstanceInformation`, causing SSM Agent to use that profile instead of DHMC.
6. Verify DNS resolution and outbound TCP 443 connectivity to the Systems Manager endpoints.
7. For private subnets, check the required VPC interface endpoints, endpoint security groups, endpoint policies, NACLs, and DNS settings.
8. Allow for the credential transition period after DHMC activation, then retry and confirm the managed-node status.

Once the cause is fixed, I would test Session Manager and Run Command and confirm that the instance remains Online.

### 18.9 DHMC vs manually attaching an EC2 instance profile

| Area | DHMC | Manual instance profile |
|---|---|---|
| Permission model | Central default role for eligible EC2 instances in an account and Region | Role/profile attached to each EC2 instance |
| Onboarding | Reduces per-instance SSM role setup | Requires profile attachment through launch configuration or instance updates |
| Scope | Account and Region | Individual instance |
| Prerequisites | IMDSv2 and SSM Agent 3.2.582.0 or later, plus network access | SSM Agent, suitable role/profile, and network access |
| Workload-specific IAM permissions | Keep application permissions separately designed and least-privileged | Can be included in the instance profile, with careful policy separation |
| Best fit | Standardized SSM permissions across an EC2 fleet | Workloads needing explicitly managed per-instance roles or designs not using DHMC |

**Interview takeaway:**

> DHMC simplifies EC2 onboarding to Systems Manager by centralizing the default managed-node IAM permissions at the account-and-Region level. It is especially useful for large and dynamically scaling EC2 fleets. It does not replace SSM Agent, IMDSv2, network connectivity, or operator-side IAM permissions. I would validate those prerequisites and check for existing instance profiles that may take precedence.

### 18.10 Official references

- [Managing EC2 instances automatically with DHMC](https://docs.aws.amazon.com/systems-manager/latest/userguide/fleet-manager-default-host-management-configuration.html)
- [Configure instance permissions for Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-instance-permissions.html)
- [Troubleshooting managed node availability](https://docs.aws.amazon.com/systems-manager/latest/userguide/fleet-manager-troubleshooting-managed-nodes.html)
- [AWS managed policy: AmazonSSMManagedEC2InstanceDefaultPolicy](https://docs.aws.amazon.com/systems-manager/latest/userguide/security-iam-awsmanpol.html)

---

## 19. Final revision checklist

- [ ] Explain what Systems Manager is and why it is used.
- [ ] Explain SSM Agent, instance profiles, IAM permissions, and endpoint connectivity.
- [ ] Configure an EC2 instance as a managed node from scratch.
- [ ] Start a Session Manager session without inbound SSH/RDP.
- [ ] Run shell and PowerShell commands using Run Command.
- [ ] Explain Run Command concurrency and error thresholds.
- [ ] Configure Patch Manager with OS-specific baselines.
- [ ] Explain patch groups, tags, scan, install, maintenance windows, and compliance.
- [ ] Describe a safe patching rollout for thousands of mixed-OS servers.
- [ ] Explain State Manager associations and configuration drift.
- [ ] Explain Inventory and its role in asset visibility.
- [ ] Explain Automation runbooks and execution roles.
- [ ] Configure SSM for private subnet instances using VPC endpoints.
- [ ] Explain hybrid activation for supported on-premises servers.
- [ ] Troubleshoot nodes that are Offline or missing.
- [ ] Explain Session Manager logging limitations and audit controls.
- [ ] Explain how to protect secrets and command output.
- [ ] Answer production scenarios using impact, prerequisites, controlled execution, validation, and documentation.

---

**Interview closing statement:**

> In production, I use AWS Systems Manager to standardize server operations across EC2 and supported hybrid environments. I combine Session Manager for secure access, Run Command for remote execution, Patch Manager for OS updates, State Manager for configuration consistency, Inventory for visibility, and Automation for repeatable runbooks. I enforce least privilege, use tags and staged rollouts, monitor compliance, retain audit logs, and validate application health after every high-impact change.


---
