# AWS Systems Manager (SSM) – Interview Quick Reference

**Audience:** Experienced AWS Systems Engineer / AWS Administrator  
**Focus:** EC2 fleet operations, secure access, patching, configuration management, automation, hybrid servers, and troubleshooting.

> **Interview approach:** Explain the impact, check prerequisites, choose the right SSM feature, control blast radius, review execution evidence, and validate application health.

---
## Youtube video reference in future
   - https://www.youtube.com/watch?v=pMM16EMCx7Y&list=PLB5_0A1072FU&index=7&pp=iAQB (AWS Systems Manager -SSM)
   - https://www.youtube.com/watch?v=7pR91eLMvNM&list=PLB5_0A1072FU&index=6 (AWS SSM DHMC Explained | Default Host Management Configuration Hands-On Demo)
   - https://www.youtube.com/watch?v=mD3aubAXVas&list=PLB5_0A1072FU&index=5 (AWS Systems Manager Run Command & SSM Documents )
   - https://www.youtube.com/watch?v=fzlhvy9C12M&list=PLB5_0A1072FU&index=4 (AWS SSM State Manager Tutorial | Hands-On Demo | Automatically Maintain EC2 Configuration )
   - https://www.youtube.com/watch?v=v6xjLL06zgU&list=PLB5_0A1072FU&index=3 (AWS SSM Hybrid Activation Demo | On-Prem Server Management Made Easy)
   - https://www.youtube.com/watch?v=u_4VLcp3TEc (AWS SSM Automation Tutorial | Build a Golden AMI with Apache)
   - https://www.youtube.com/watch?v=ggIqRwP7VT0&list=PLB5_0A1072FU&index=2 (AWS SSM Patch Manager Hands-On Demo | Scan & Patch EC2 Instances)
   - https://www.youtube.com/watch?v=6QEdcQkbqvo&list=PLB5_0A1072FU&index=1 (Ep 8 | AWS SSM Parameter Store | Secure Secrets & Configurations)
## 1. What is AWS Systems Manager?

AWS Systems Manager is a centralized AWS operations service used to manage, automate, and troubleshoot supported EC2 instances and hybrid managed nodes (on-premises servers and other-cloud VMs).

**Common use cases**
- Secure server access without opening inbound SSH/RDP – Session Manager.
- Execute commands across multiple servers – Run Command.
- Automate OS patching – Patch Manager.
- Maintain a desired configuration – State Manager.
- Collect OS and installed-software details – Inventory.
- Execute multi-step operational workflows – Automation.
- Store configuration values and encrypted parameters – Parameter Store.
- Schedule maintenance activities – Maintenance Windows.

**Interview one-liner:**  
AWS Systems Manager centrally manages EC2 and supported hybrid servers. I use it for secure access, remote command execution, patching, configuration enforcement, inventory, and operational automation.

## 2. Core components – know when to use each

| Feature | Purpose | Example |
|---|---|---|
| Session Manager | Interactive shell / PowerShell access | Access a private EC2 instance without SSH/RDP |
| Run Command | On-demand, non-interactive command execution | Run `df -h` on 100 instances |
| State Manager | Maintain desired configuration through associations | Ensure an agent is installed and a service is running |
| Patch Manager | Scan and install approved OS patches | Monthly Linux/Windows patching |
| Automation | Multi-step runbook, including AWS API actions | Create an AMI and perform a controlled remediation |
| Inventory | Collect OS, application, and configuration metadata | Find servers with an outdated package |
| Parameter Store | Central configuration and SecureString storage | Store application settings and encrypted values |
| Maintenance Windows | Schedule and control operational tasks | Run patching during an approved window |
| Distributor | Package and distribute software | Deploy an approved agent |
| Fleet Manager | Centralized managed-node administration | Review node details and perform supported tasks |
| Quick Setup | Simplify common SSM configuration at scale | Configure host management or patch policies |

**Easy distinction**
- Run Command = “Run this now.”
- State Manager = “Keep this configuration correct.”
- Session Manager = “Give me an interactive shell.”
- Automation = “Execute these workflow steps.”
- Inventory = “Tell me what is installed/configured.”
- Patch Manager = “Scan/install approved OS patches.”

## 3. How Systems Manager works

1. Administrator/operator is authorized through IAM.
2. SSM Agent runs on the managed node.
3. EC2 uses an instance profile or eligible DHMC configuration; hybrid nodes use hybrid activation credentials/role.
4. SSM Agent initiates outbound HTTPS communication to Systems Manager endpoints.
5. Systems Manager delivers the task/session and receives status/output.

```text
Administrator (Console / CLI)
          |
          v
    IAM permissions
          |
          v
 AWS Systems Manager
          |
          | task / session / association
          v
      SSM Agent
          |
          | outbound HTTPS TCP 443
          v
 SSM service endpoints
```

**Important:** SSM normally does not require inbound SSH TCP 22 or RDP TCP 3389. The node must have working outbound connectivity to the required endpoints.

## 4. Make an EC2 instance a managed node

### Prerequisites

- Supported OS/version.
- SSM Agent installed and running.
- IAM permissions for the agent.
- Outbound TCP 443 connectivity to required Systems Manager endpoints.
- Operator IAM permissions for the SSM actions being performed.

### EC2 instance profile setup

1. Create an IAM role trusted by EC2.
2. Attach `AmazonSSMManagedInstanceCore` (or an appropriately scoped equivalent).
3. Attach the role to the EC2 instance as an **instance profile**.
4. Verify SSM Agent and network connectivity.
5. Confirm the node is **Online** in Systems Manager → Managed nodes / Fleet Manager.

**Linux checks**
```bash
sudo systemctl status amazon-ssm-agent
sudo systemctl enable amazon-ssm-agent
sudo systemctl restart amazon-ssm-agent
sudo journalctl -u amazon-ssm-agent --since "30 minutes ago"
sudo tail -n 100 /var/log/amazon/ssm/amazon-ssm-agent.log
```

Ubuntu installed through Snap may use:
```bash
sudo snap services amazon-ssm-agent
```

**Windows PowerShell**
```powershell
Get-Service AmazonSSMAgent
Start-Service AmazonSSMAgent
Set-Service AmazonSSMAgent -StartupType Automatic
```

**Verify using CLI**
```bash
aws ssm describe-instance-information \
  --filters Key=InstanceIds,Values=i-0123456789abcdef0 \
  --region ap-south-1
```

### Three managed-node onboarding methods

| Method | Used for | How it works |
|---|---|---|
| EC2 instance profile | EC2 | Attach an EC2 IAM role with SSM permissions |
| DHMC | Eligible EC2 instances | Configure a default Systems Manager host-management role at account-and-Region level |
| Hybrid Activation | On-premises / other-cloud servers | Register using Activation ID and Activation Code; node ID generally starts with `mi-` |

**DHMC interview points**
- Default Host Management Configuration is configured per AWS account and Region.
- It can remove the need to attach a dedicated SSM instance profile to every eligible EC2 instance.
- SSM Agent, supported configuration, network connectivity, and operator permissions are still required.
- Do not assume every EC2 instance automatically becomes managed; validate eligibility and prerequisites.
- An existing instance profile can affect which credentials the agent uses. Check the actual credential/role configuration when onboarding fails.

## 5. Session Manager

Provides interactive Linux shell or Windows PowerShell access without inbound SSH/RDP.

**Configuration checklist**
1. Node is Online and SSM Agent is healthy.
2. Node role has required SSM permissions.
3. Operator has permissions to start/end sessions.
4. Required Systems Manager endpoints are reachable.
5. Configure session preferences, KMS encryption, and CloudWatch Logs/S3 logging as required.

**Why use it?**
- Avoid public SSH/RDP exposure and reduce bastion-host dependency.
- Use IAM-based access control.
- Centralize session logging where supported.

**Logging caveat:** Standard interactive sessions can be logged when configured. Port-forwarding and SSH-over-Session-Manager sessions do not provide the same command-content logging. Use host-level audit controls as well.

CLI:
```bash
aws ssm start-session --target i-0123456789abcdef0 --region ap-south-1
```
CLI-based sessions require AWS CLI v2 and the Session Manager plugin.

## 6. Run Command

Runs commands/scripts non-interactively on one or many managed nodes.

**Common documents**
- `AWS-RunShellScript` – Linux.
- `AWS-RunPowerShellScript` – Windows.
- Custom Command documents – organization-specific tasks.

Example:
```bash
aws ssm send-command \
  --instance-ids "i-0123456789abcdef0" \
  --document-name "AWS-RunShellScript" \
  --parameters '{"commands":["hostname","uptime","df -h","df -i"]}' \
  --region ap-south-1
```

Check execution:
```bash
aws ssm list-command-invocations \
  --command-id "<command-id>" \
  --details \
  --region ap-south-1
```

### Fleet targeting and blast-radius controls

Use tags such as `Environment=Production`, `Application=Payments`, or `Role=WebServer` rather than maintaining large instance-ID lists.

```bash
aws ssm send-command \
  --targets "Key=tag:Environment,Values=Production" \
  --document-name "AWS-RunShellScript" \
  --parameters '{"commands":["hostname","df -h"]}' \
  --max-concurrency "10%" \
  --max-errors "1" \
  --region ap-south-1
```

- **Max concurrency:** Limits how many targets execute simultaneously.
- **Max errors:** Stops sending the command to additional targets after the configured error threshold is exceeded. Already-running invocations may still finish.
- Validate the target count and tags before execution.
- Test on one node/canary group, then expand in waves.

### Run Command output

| Destination | Use |
|---|---|
| Systems Manager result | Immediate status and limited command output |
| Amazon S3 | Durable output retention and later review |
| CloudWatch Logs | Centralized search, monitoring, and alerting |

S3/CloudWatch output is optional. Configure it explicitly and grant the managed-node role the required destination permissions. Protect logs with encryption, access controls, and retention policies.

## 7. State Manager

State Manager maintains a desired configuration on managed nodes through **associations**.

An association connects:
- An SSM Document.
- Document parameters.
- Target nodes (IDs/tags or supported target selectors).
- A schedule / execution frequency.

**Examples**
- Ensure a monitoring agent is installed.
- Ensure Apache is enabled and running.
- Apply a standard configuration script periodically.
- Maintain a required security setting.

**Important:** State Manager does not magically enforce a setting continuously. The association runs at its configured frequency; drift can remain until the next execution. The document/script should be idempotent and designed to check and correct the desired state.

Example association:
```bash
aws ssm create-association \
  --name "AWS-RunShellScript" \
  --association-name "Daily-Health-Check" \
  --targets "Key=tag:Environment,Values=Production" \
  --parameters '{"commands":["hostname","uptime","df -h"]}' \
  --schedule-expression "rate(1 day)" \
  --region ap-south-1
```

## 8. SSM Documents

An SSM Document is a reusable YAML/JSON instruction template used by Systems Manager.

| Document type | Purpose |
|---|---|
| Command | Execute commands/scripts on managed nodes |
| Automation | Orchestrate multi-step workflows and AWS API actions |
| Session | Configure session behavior |
| Policy | Policy-oriented behavior for supported capabilities |

**Examples**
- `AWS-RunShellScript`
- `AWS-RunPowerShellScript`
- `AWS-RunPatchBaseline`
- `AWS-ConfigureAWSPackage`

**Production points**
- Use parameters instead of hardcoding environment-specific values.
- Version-control custom documents and review changes.
- Test before production; use idempotency, timeouts, error handling, and validation.
- Restrict who can create, update, share, and execute privileged documents.
- Never hardcode secrets in document content.

## 9. Patch Manager and Maintenance Windows

### Key concepts

| Item | Meaning |
|---|---|
| Patch baseline | Defines approved/rejected patches and approval rules |
| Patch group | Tag-based mapping to a baseline in the patch-group workflow |
| Scan | Detects missing patches and updates compliance |
| Install | Installs approved patches |
| Maintenance Window | Defines when scheduled maintenance tasks can run |
| Patch compliance | Reports whether nodes meet the configured patch requirements |
| Patch policy / Quick Setup | Helps coordinate patching at fleet/account/Region scale |

A patch baseline is OS-specific. Use appropriate baselines for each supported OS family/version.

### Production patching sequence

1. Inventory OS versions and classify servers by application, environment, and criticality.
2. Confirm SSM Agent, permissions, repository access, and OS support.
3. Define OS-specific patch baselines and approval delays.
4. Scan first and review missing patches.
5. Test installation in Dev and Pre-Prod.
6. Schedule production through Maintenance Windows.
7. Patch a canary / small batch first.
8. Set concurrency, error threshold, and reboot behavior.
9. Validate application health after each wave.
10. Review compliance and track exceptions with owners.

**Do not promise zero downtime.** Multi-instance applications may be patched in batches while maintaining healthy capacity. Single-instance/stateful systems may need an approved outage or tested failover plan.

### Useful patch command
```bash
aws ssm send-command \
  --instance-ids "i-0123456789abcdef0" \
  --document-name "AWS-RunPatchBaseline" \
  --parameters '{"Operation":["Scan"]}' \
  --region ap-south-1
```
Use the appropriate patch workflow and parameters for the OS and intended operation. Patch Manager's scan/install workflow should be preferred over ad hoc package commands for managed patch compliance.

## 10. Inventory

Collects metadata such as OS details, installed applications, network configuration, and supported configuration data.

- Configure Inventory collection through Systems Manager (commonly using a State Manager association).
- Select inventory types and target managed nodes.
- Query/filter the collected data to identify outdated software or configuration differences.
- Inventory provides visibility; use State Manager, Patch Manager, AWS Config, or another control when enforcement/remediation is required.

## 11. Automation and Maintenance Windows

**Automation**
- Runs Automation runbooks for multi-step operational workflows.
- Can perform AWS API actions and supported managed-node operations.
- Examples: create an AMI, stop/start an instance, perform a controlled remediation.
- Review runbook steps, parameters, execution role, approvals, and outputs.

**Maintenance Windows**
- Schedules Run Command, Automation, patching, and supported tasks.
- Configure schedule/time zone, duration, cutoff, targets, task priority, concurrency, error threshold, and task execution role.
- A Maintenance Window is a scheduler/control mechanism; it does not replace the patch baseline.

## 12. Private subnet and VPC endpoint setup

Private-subnet instances can use SSM without a public IP or internet gateway if a private path to the required service endpoints exists.

Common interface endpoints (depending on Region, agent version, and feature):
- `com.amazonaws.<region>.ssm`
- `com.amazonaws.<region>.ssmmessages`
- `com.amazonaws.<region>.ec2messages` where required

**Checklist**
1. Enable VPC DNS support and DNS hostnames as required.
2. Create required interface endpoints in suitable subnets.
3. Enable Private DNS where appropriate.
4. Endpoint security group: allow inbound TCP 443 from managed-node security group/subnet.
5. Instance security group: allow outbound TCP 443.
6. Check NACLs, DNS resolution, endpoint policies, and proxy configuration.
7. Add S3 / CloudWatch Logs endpoints if those services must be reached privately.
8. Verify SSM Agent logs and node Online status.

**Common mistake:** Creating only the `ssm` endpoint and assuming every SSM feature will work. Session Manager commonly needs the `ssmmessages` communication path. Confirm endpoint requirements for the specific Region and feature.

## 13. Hybrid Activation – on-premises and other-cloud servers

Used to register supported non-EC2 servers/VMs with Systems Manager.

**Key points**
- Create a Hybrid Activation and select the IAM service role.
- Activation generates an **Activation ID** and **Activation Code**.
- Install/run SSM Agent and register the server in the same Region as the activation.
- Registered hybrid managed-node IDs generally start with `mi-`.
- Server needs outbound TCP 443 connectivity to required endpoints.
- Protect Activation Code as a secret; set an appropriate expiry and registration limit.

**Troubleshooting:** Check activation expiry/limit, Region, registration command, service role trust (`ssm.amazonaws.com`), SSM Agent, DNS/proxy/firewall, and outbound TCP 443.

**Remember:** EC2 instance profile = EC2 role; DHMC = default role for eligible EC2 nodes; Hybrid Activation = external server registration.

## 14. Parameter Store – quick interview reference

### What is Parameter Store?

AWS Systems Manager Parameter Store is a centralized store for named configuration values and encrypted parameters. Applications and EC2 instances can retrieve values at runtime using IAM-authorized AWS APIs, avoiding hardcoded configuration.

**Common uses**
- Application configuration: URLs, ports, feature flags, environment settings.
- Environment-specific values: Dev, Test, and Prod configuration.
- Encrypted values: SecureString parameters where suitable.
- Centralized configuration shared by multiple authorized instances/applications.

### Parameter types

| Type | Use |
|---|---|
| `String` | Plain-text value, e.g. DB endpoint, port, log level |
| `StringList` | Comma-separated plain-text values |
| `SecureString` | Encrypted value using AWS KMS |

**SecureString notes**
- Parameter Store uses KMS to encrypt/decrypt SecureString values.
- You can use the AWS managed key `aws/ssm` or a customer managed symmetric KMS key.
- Access requires both relevant SSM permissions and KMS decrypt permission (subject to key policy/grants).
- Parameter name/description/metadata are not encrypted; the SecureString value is encrypted.
- For secrets needing automatic rotation or richer secret lifecycle management, AWS recommends Secrets Manager.

### Parameter hierarchy

Use slash-separated names to organize by application/environment/service.

```text
/myapp/dev/db/host
/myapp/dev/db/username
/myapp/dev/db/password
/myapp/dev/api/url
/myapp/prod/db/host
/myapp/prod/db/username
/myapp/prod/db/password
/myapp/prod/api/url
```

- Maximum hierarchy depth: **15 levels**.
- Use consistent naming by application/environment/component.
- IAM can restrict access to paths such as `/myapp/dev/*` or `/myapp/prod/*`.
- `GetParametersByPath` can retrieve parameters below a path; use `--recursive` to include nested levels.

**IAM security warning:** `GetParametersByPath` authorizes access at the requested path. Permission to retrieve a parent path can expose descendants, even if a child parameter is denied for a different action. Avoid granting broad parent-path access when child-level isolation is required.

### Common APIs / CLI

**Create a plain String**
```bash
aws ssm put-parameter \
  --name "/myapp/dev/db/host" \
  --value "dev-db.example.internal" \
  --type "String" \
  --region ap-south-1
```

**Create a SecureString**
```bash
aws ssm put-parameter \
  --name "/myapp/prod/db/password" \
  --value "REPLACE_WITH_SECRET" \
  --type "SecureString" \
  --key-id "alias/aws/ssm" \
  --region ap-south-1
```
For production, avoid placing real secrets in shell history or scripts. Use a secure input/deployment mechanism.

**Get one parameter**
```bash
aws ssm get-parameter \
  --name "/myapp/dev/db/host" \
  --region ap-south-1
```

**Get and decrypt one SecureString**
```bash
aws ssm get-parameter \
  --name "/myapp/prod/db/password" \
  --with-decryption \
  --region ap-south-1
```

**Get multiple named parameters**
```bash
aws ssm get-parameters \
  --names "/myapp/dev/db/host" "/myapp/dev/db/username" \
  --with-decryption \
  --region ap-south-1
```

**Get all parameters under a path**
```bash
aws ssm get-parameters-by-path \
  --path "/myapp/dev/" \
  --recursive \
  --with-decryption \
  --region ap-south-1
```

| API / CLI | Purpose |
|---|---|
| `GetParameter` / `get-parameter` | Retrieve one exact parameter |
| `GetParameters` / `get-parameters` | Retrieve multiple explicitly named parameters |
| `GetParametersByPath` / `get-parameters-by-path` | Retrieve parameters under a hierarchy path |

### Standard vs Advanced tiers

| Feature | Standard | Advanced |
|---|---:|---:|
| Max value size | 4 KB | 8 KB |
| Parameter count per account/Region | 10,000 | 100,000 |
| Parameter policies | No | Yes |
| Share across accounts | No | Yes |
| Cost | No additional charge | Charges apply |

Use Standard for most configuration values. Use Advanced only when you need larger values, parameter policies, or cross-account sharing. An Advanced parameter cannot be downgraded to Standard; recreate it as Standard if appropriate.

### Parameter Store vs Secrets Manager

| Parameter Store | Secrets Manager |
|---|---|
| General configuration and parameter storage | Purpose-built secret lifecycle management |
| Supports String, StringList, SecureString | Stores secrets and supports rotation workflows |
| SecureString encryption through KMS | KMS encryption and managed secret features |
| Good for configuration and simpler encrypted values | Prefer for credentials requiring automatic rotation and richer lifecycle controls |

### Parameter Store scenario questions

**Q1. How do multiple EC2 instances retrieve the same application configuration?**  
Store values under a shared hierarchy such as `/myapp/prod/*`. Attach an IAM role to the instances with read-only access to only the required parameter path and KMS decrypt permission for SecureString values. The application retrieves the parameters at runtime using the AWS SDK/CLI. Do not hardcode secrets in AMIs or user data.

**Q2. How do you separate Dev and Prod parameters?**  
Use separate paths such as `/myapp/dev/*` and `/myapp/prod/*`, then scope IAM policies so Dev roles cannot read Prod parameters.

**Q3. An application can read a SecureString but gets AccessDenied during decryption. What do you check?**  
Check `ssm:GetParameter`/`ssm:GetParameters` permissions, the `WithDecryption` request, `kms:Decrypt`, the KMS key policy/grants, and whether the parameter uses the expected key.

**Q4. How do you retrieve every parameter for an application environment?**  
Use `GetParametersByPath` with the environment path and recursive retrieval. Use `WithDecryption` only when SecureString values are required and the caller is authorized.

**Q5. Parameter Store or Secrets Manager for database passwords that rotate automatically?**  
Use Secrets Manager when automatic rotation and secret lifecycle management are required. Parameter Store SecureString is suitable for encrypted configuration values and simpler secret storage, but it is not a substitute for managed rotation.

**Q6. A developer is allowed to read `/myapp/prod/` but should not read `/myapp/prod/db/password`. What is the risk?**  
A broad `GetParametersByPath` permission on the parent path can return descendants. Do not rely only on a child-level deny for other actions; design path permissions carefully and avoid granting parent-path retrieval to that principal.

## 15. Troubleshooting managed nodes – interview order

When a node is missing or Offline, investigate in this order:

1. **Instance/server:** Running and in the correct account/Region?
2. **Agent:** Installed, current, and running?
3. **Identity:** Correct EC2 instance profile / DHMC / hybrid registration role?
4. **IAM:** Agent permissions and operator permissions correct?
5. **Network:** DNS, routes, outbound TCP 443, proxy, SG egress, NACLs?
6. **VPC endpoints:** Required endpoints exist, Private DNS works, endpoint SG allows TCP 443, endpoint policy is not restrictive?
7. **Platform:** OS/version and agent supported for the required feature?
8. **Logs:** SSM Agent logs and command/session invocation details?

**Linux**
```bash
sudo systemctl status amazon-ssm-agent
sudo journalctl -u amazon-ssm-agent --since "30 minutes ago"
sudo tail -n 200 /var/log/amazon/ssm/amazon-ssm-agent.log
```

**Windows**
```powershell
Get-Service AmazonSSMAgent
Get-WinEvent -LogName Application -MaxEvents 100
```

### Common symptoms

| Symptom | Likely cause / checks |
|---|---|
| Instance not listed | Agent missing/stopped, wrong role, wrong Region, no network |
| Node Offline | TCP 443, DNS, proxy, endpoint SG/policy, agent logs |
| Run Command AccessDenied | Operator IAM, document permission, target permission |
| Command delivered but failed | OS command syntax, privilege, package repo, disk space, dependencies, exit code |
| Session Manager fails | Operator IAM, node role, `ssmmessages`, session preferences, KMS/logging setup |
| Patch scan fails | Unsupported OS, baseline, repo access, agent |
| Patch install fails | Package conflict/lock, insufficient disk, repository unavailable, reboot issue |
| S3 output missing | Bucket policy, Region, encryption/KMS, node-role write permissions |
| CloudWatch output missing | Output not enabled, log group, node-role Logs permissions |
| Only some nodes fail | Compare OS, agent version, tags, subnet, IAM, repositories |

## 16. Real-world scenario-based interview questions

### Scenario 1: You manage 1,000 EC2 instances with mixed Linux and Windows OS. How do you automate patching?

**Answer:** Inventory the fleet and classify by OS/version, environment, application, and criticality. Confirm SSM prerequisites and OS support. Use OS-specific patch baselines, scan first, test in Dev/Pre-Prod, then schedule production Maintenance Windows. Patch in canary waves with concurrency/error thresholds and defined reboot behavior. Validate application health and compliance after each wave.

### Scenario 2: How do you maintain consistent configuration across 500 EC2 instances?

**Answer:** Use State Manager associations with tested, idempotent SSM Documents and tag-based targets. Use Inventory to understand current state and association compliance to identify drift. For one-time fixes use Run Command; for OS patching use Patch Manager. Version-control the configuration and monitor failures.

### Scenario 3: An EC2 instance is not appearing in Systems Manager. How do you troubleshoot?

**Answer:** Check instance state, SSM Agent status, instance profile/DHMC, required IAM permissions, and outbound TCP 443 connectivity. Verify DNS, routes, SG egress, NACLs, proxy, VPC endpoint SG/policy, Region, OS support, and agent logs.

### Scenario 4: You need to access a private EC2 instance, but SSH/RDP is prohibited. What do you use?

**Answer:** Use Session Manager. Confirm the node is Online, SSM Agent and node permissions are correct, and the required endpoints are reachable. Grant the operator least-privilege session permissions and configure supported session logging/KMS encryption.

### Scenario 5: Run Command failed on 30 out of 200 instances. What next?

**Answer:** Review command ID and per-instance invocation details. Group failures by OS, subnet, agent, IAM, command output, and dependencies. Fix the common cause, test on a canary, then rerun only failed/affected nodes. Use concurrency/error thresholds for future runs.

### Scenario 6: How do you patch production without causing application downtime?

**Answer:** Coordinate with application owners. For a multi-instance service, maintain healthy capacity and patch nodes in batches behind the load balancer. Start with a canary, validate health, then continue. For single-instance/stateful systems, arrange an approved outage or tested failover plan; do not assume patching is downtime-free.

### Scenario 7: Linux patch installation fails. What do you check?

**Answer:** Review Patch Manager output and package-manager logs. Check disk space/inodes, repository/DNS connectivity, package locks, dependencies, excluded packages, baseline rules, OS support, and reboot status. Resolve the root cause, rescan, and retry approved patches.

### Scenario 8: Windows servers need monthly security updates and reboot. How do you automate?

**Answer:** Use a Windows patch baseline with approved classifications and rules. Target using tags and run Patch Manager in a Maintenance Window. Configure reboot behavior, concurrency, and error threshold. Verify patch compliance, Windows Update/event logs, reboot state, services, and application health.

### Scenario 9: Private subnet EC2 has no internet access. Can SSM still work?

**Answer:** Yes. Create required Systems Manager interface endpoints with Private DNS. Allow TCP 443 from the instance security group to endpoint security groups. Verify DNS, NACLs, endpoint policies, and any additional S3/CloudWatch endpoints needed. No public IP is required.

### Scenario 10: How do you manage on-premises Linux/Windows servers with SSM?

**Answer:** Use Hybrid Activation. Create activation with an IAM service role, install SSM Agent, register with Activation ID/Code in the same Region, and ensure outbound TCP 443. Protect activation credentials and verify the `mi-` managed-node ID is Online.

### Scenario 11: A script must run across all production servers. How do you reduce risk?

**Answer:** Validate the script and test in non-production. Confirm tag target count, run a canary, set conservative concurrency and error thresholds, configure output logging, use least-privilege IAM, and execute during an approved change window. Pause rollout if failures exceed the threshold.

### Scenario 12: Ensure a monitoring agent is installed and running on every EC2 instance.

**Answer:** Use State Manager with a tested document that checks, installs, enables, and starts the agent. Target by tags and monitor association compliance. Include the agent in the golden AMI/bootstrap process for new instances.

### Scenario 13: How would you automatically remediate a known operational issue?

**Answer:** Use an Automation runbook or an EventBridge-triggered workflow. Validate the target and preconditions, collect diagnostics, execute the approved remediation, and verify application health. Include least privilege, idempotency, timeouts, retries, logs, and approval gates for high-impact actions.

### Scenario 14: A managed node is marked non-compliant. What does it mean?

**Answer:** It failed a reported requirement such as patch compliance or a State Manager association. Identify the compliance type and failed item, inspect execution history/output, check platform and prerequisites, remediate the cause, rerun the operation/scan, and confirm compliance.

### Scenario 15: How do you securely store application configuration and passwords?

**Answer:** Use Parameter Store for configuration and suitable SecureString values, or Secrets Manager when managed rotation/lifecycle features are required. Give the EC2 role access only to required paths and KMS decrypt permission. Retrieve at runtime and never expose values in logs, AMIs, user data, or scripts.

### Scenario 16: Difference between Run Command and Session Manager?

**Answer:** Run Command executes a defined script non-interactively on one or many nodes. Session Manager provides an interactive shell/PowerShell session. Use Run Command for fleet tasks and Session Manager for interactive troubleshooting.

### Scenario 17: Difference between State Manager and Automation?

**Answer:** State Manager maintains desired node configuration through recurring associations. Automation runs a multi-step operational workflow, often including AWS API actions. Use State Manager to keep an agent/configuration present; use Automation for controlled remediation or infrastructure procedures.

### Scenario 18: How do you manage patching across multiple AWS accounts and Regions?

**Answer:** Standardize tags, baselines, and rollout rings. Use Systems Manager Quick Setup/patch policies where appropriate. Validate roles, agent, endpoints, OS support, and repositories in every account/Region. Use account/Region-aware maintenance windows and centralized compliance reporting.

### Scenario 19: Patch job succeeded, but the application is down. What do you do?

**Answer:** Treat it as an application incident. Check EC2/system status, reboot, services, application logs, dependencies, load balancer health, and recent package/kernel changes. Follow the tested recovery plan (failover, restore, or rollback). Pause later patch waves until the cause is understood.

### Scenario 20: How do you prevent a patch task from affecting the entire fleet simultaneously?

**Answer:** Separate targets by environment/application, preview tag matches, patch a canary first, and configure concurrency/error thresholds. Expand in waves only after OS and application validation. Maintain a recovery plan and approved change window.

### Scenario 21: How do you centrally identify installed software versions?

**Answer:** Configure Systems Manager Inventory for the required managed nodes and inventory types. Query/filter the collected application and OS data. Use the results for asset visibility; pair with State Manager/Patch Manager/AWS Config if enforcement is needed.

### Scenario 22: How do you audit Systems Manager access?

**Answer:** Use CloudTrail for Systems Manager API activity. Configure Session Manager logging to CloudWatch Logs or S3 where supported, with KMS encryption and restricted access. Retain host-level audit logs because not every session type records command content.

### Scenario 23: A developer can see an instance but cannot start a Session Manager session. What do you check?

**Answer:** Visibility and session access are separate permissions. Check operator permissions for session actions and target access, node IAM role, SSM Agent status, `ssmmessages` connectivity, session preferences, and KMS/logging permissions if configured.

### Scenario 24: State Manager keeps reverting a setting changed by another automation tool. What do you do?

**Answer:** Identify the source of truth and assign one tool ownership of that setting. Stop conflicting automation, align the desired configuration, and document ownership. Competing configuration managers create drift and instability.

### Scenario 25: How do you ensure newly launched Auto Scaling instances receive the standard configuration?

**Answer:** Ensure new instances register as managed nodes and receive consistent tags. Use a State Manager association targeting those tags or bake baseline software into a golden AMI/bootstrap process. Verify new nodes match the target rules and monitor association execution.

### Scenario 26: Run Command says Success, but the application is not responding. Why?

**Answer:** A successful command only confirms the command returned success. Check service status, process, listening port, application logs, dependencies, load balancer target health, and a real application health check.

### Scenario 27: SSM Agent is running, but the node remains Offline. What next?

**Answer:** Check whether the agent can obtain credentials from the instance profile/DHMC, then verify DNS and outbound TCP 443 to the required endpoints. Inspect SG egress, NACLs, proxy, endpoint SG/policy, Region, and agent logs.

### Scenario 28: Run Command output is missing from S3/CloudWatch. What do you check?

**Answer:** Confirm output destination was enabled in the request. Check the managed-node role's S3 or CloudWatch Logs permissions, bucket/log group policy, KMS key permissions, Region, and retention/configuration.

### Scenario 29: A SecureString parameter returns AccessDenied. How do you troubleshoot?

**Answer:** Check SSM read permission, `WithDecryption`, `kms:Decrypt`, KMS key policy/grants, and whether the caller is allowed to use the specific key. Also verify that the parameter is in the expected account and Region.

### Scenario 30: An EC2 fleet needs a shared configuration but Dev must not read Prod values. How do you design it?

**Answer:** Use separate paths such as `/app/dev/*` and `/app/prod/*`. Attach distinct IAM roles/policies scoped to each environment. For SecureString values, scope KMS decrypt permissions too. Avoid broad parent-path `GetParametersByPath` grants that can expose descendant parameters.

### Scenario 31: How do you automate EC2 instance creation, HTTPD installation, AMI creation and EC2 termination using AWS Systems Manager without manually connecting to the instance?

## 17. Quick comparison – final revision

| Interview topic | Quick answer |
|---|---|
| SSM Agent | Runs on node, receives/executes tasks, returns status |
| `AmazonSSMManagedInstanceCore` | Common AWS managed policy for EC2 SSM agent permissions |
| Instance profile | IAM role attached to EC2 |
| DHMC | Default host management role for eligible EC2 instances per account/Region |
| Hybrid Activation | Registers supported external servers; managed ID starts `mi-` |
| Session Manager | Interactive shell without inbound SSH/RDP |
| Run Command | On-demand non-interactive execution |
| State Manager | Recurring desired-state association |
| Association | Document + parameters + targets + schedule |
| Automation | Multi-step runbook/workflow |
| Patch baseline | Patch approval/rejection rules |
| Maintenance Window | Schedule and control maintenance tasks |
| Inventory | Collects machine/software metadata |
| Parameter Store | Central configuration and SecureString values |
| SecureString | KMS-encrypted parameter value |
| `GetParameter` | Retrieve one named parameter |
| `GetParameters` | Retrieve multiple named parameters |
| `GetParametersByPath` | Retrieve parameters under a path |
| SSM network | Outbound TCP 443 to required endpoints |
| Run Command output | Systems Manager result, S3, and/or CloudWatch Logs |
| Concurrency | Limits simultaneous target execution |
| Error threshold | Stops dispatch to additional nodes after threshold |

### Essential commands to remember

```bash
# Agent status
sudo systemctl status amazon-ssm-agent

# Managed nodes
aws ssm describe-instance-information --region ap-south-1

# Run a command
aws ssm send-command \
  --instance-ids "i-0123456789abcdef0" \
  --document-name "AWS-RunShellScript" \
  --parameters '{"commands":["hostname","uptime","df -h"]}' \
  --region ap-south-1

# Check command output
aws ssm list-command-invocations \
  --command-id "<command-id>" --details --region ap-south-1

# Start interactive session
aws ssm start-session --target "i-0123456789abcdef0" --region ap-south-1

# Retrieve one parameter
aws ssm get-parameter --name "/app/dev/db/host" --region ap-south-1

# Retrieve SecureString with decryption
aws ssm get-parameter --name "/app/prod/db/password" \
  --with-decryption --region ap-south-1

# Retrieve hierarchy
aws ssm get-parameters-by-path --path "/app/dev/" \
  --recursive --with-decryption --region ap-south-1
```

### Experienced-candidate answer framework

For any production scenario, answer in this order:

1. **Impact:** Affected servers, applications, users, and severity.
2. **Prerequisites:** Agent, IAM, network, OS support, and target selection.
3. **Correct feature:** Session Manager, Run Command, State Manager, Patch Manager, Automation, Inventory, or Parameter Store.
4. **Risk control:** Test, canary, approvals, concurrency, error threshold, maintenance window, recovery plan.
5. **Execution evidence:** Per-node status, output, logs, and compliance.
6. **Business validation:** Service health, application transactions, monitoring, and load balancer health.
7. **Closure:** Root cause, exceptions, documentation, and preventive action.

**Interview closing statement:**  
I use Systems Manager to standardize operations across EC2 and supported hybrid servers. I choose the right feature for the task, use tags and least-privilege IAM, control blast radius through staged execution, retain audit evidence, and validate application health rather than relying only on command success.

## 18. Official AWS references

- [Systems Manager overview](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html)
- [Setting up Systems Manager for EC2 instances](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-instance-permissions.html)
- [SSM Agent](https://docs.aws.amazon.com/systems-manager/latest/userguide/ssm-agent.html)
- [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html)
- [State Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-state.html)
- [Patch Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-patch.html)
- [Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [Parameter hierarchies](https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-paramstore-hierarchies.html)
- [SecureString and KMS](https://docs.aws.amazon.com/systems-manager/latest/userguide/secure-string-parameter-kms-encryption.html)
- [Hybrid and multicloud managed nodes](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-managedinstances.html)
- [VPC endpoints for Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html)
