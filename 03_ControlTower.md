# AWS Control Tower: Landing Zone, Multi-Account Governance and Security

## 1. Overview

**AWS Control Tower** is a managed AWS service for establishing and governing a secure, well-architected multi-account environment. It builds on **AWS Organizations**, **AWS IAM Identity Center**, **AWS CloudTrail**, **AWS Config**, and other services.

AWS describes initial setup as possible in **under 30 minutes** for supported configurations. Actual deployment and organizational onboarding vary with prerequisites, account enrollment, Regions, and customizations. Control Tower is not a substitute for workload security architecture or regulatory assessment.

### Why use it?
- Establish a standardized **landing zone** with fewer manual steps.
- Separate production, development, testing, sandbox, security, and shared-service workloads into accounts.
- Apply central governance controls to organizational units (OUs).
- Provision governed accounts with **Account Factory**.
- Centralize audit logs and security access.
- Monitor control compliance and drift continuously.
- Extend the baseline with approved third-party products and infrastructure automation.

### Common use cases
1. Deploy or migrate applications into governed accounts quickly.
2. Provision accounts with consistent baselines and access.
3. Restrict AWS Region usage to support data-residency requirements, with exceptions for global services and applicable service behavior.
4. Improve agility without surrendering central security oversight.

## 2. How AWS Control Tower Works

Think of the lifecycle as **Enable → Provision → Operate**:

1. **Enable:** Configure the landing zone, core accounts, IAM Identity Center, organizational structure, and mandatory controls.
2. **Provision:** Create or enroll accounts in registered OUs, apply baselines, and enable additional controls.
3. **Operate:** Review compliance and drift, investigate findings, update controls, and manage account lifecycle changes.

A landing zone provides the initial multi-account foundation, not a complete enterprise network or all required workload protections.

## 3. Reference Architecture

```mermaid
flowchart TB
    M[Management Account<br/>AWS Control Tower] --> O[AWS Organizations]
    M --> I[AWS IAM Identity Center]
    M --> F[Account Factory<br/>AWS Service Catalog]
    M --> S[CloudFormation StackSets<br/>Baseline deployment]
    O --> SEC[Security OU]
    O --> W[Workloads OU]
    SEC --> L[Log Archive Account<br/>Centralized CloudTrail and Config logs]
    SEC --> A[Audit Account<br/>Cross-account security access]
    W --> P[Production Account]
    W --> D[Development Account]
    W --> T[Testing / Sandbox Account]
    F -. provisions .-> P
    F -. provisions .-> D
    S -. baseline .-> P
    S -. baseline .-> D
    P -. audit logs .-> L
    D -. audit logs .-> L
    A -. security review .-> P
    A -. security review .-> D
```

**Architecture notes**
- **Management account:** Owns AWS Organizations and Control Tower administration; avoid hosting routine workloads here.
- **Security OU:** Commonly contains **Log Archive** and **Audit** accounts, with the exact setup depending on landing-zone configuration.
- **Log Archive account:** Central destination for supported organization audit/configuration logs.
- **Audit account:** Supports cross-account security and compliance review via delegated access and configured roles.
- **Workload OUs:** Group accounts by governance needs, for example Production, Non-Production, and Sandbox.
- **Account baseline:** Standard Control Tower resources and governance configurations deployed during account enrollment.
- **Network baseline:** Additional VPC, subnet, routing, DNS, or connectivity design is organization-specific; do not assume Control Tower automatically deploys a complete enterprise network.

## 4. Key Components

| Component | Purpose |
|---|---|
| AWS Organizations | Accounts, OUs, consolidated billing, and organization policies |
| AWS Control Tower | Landing-zone setup, account governance, controls, compliance visibility |
| AWS IAM Identity Center | Federated workforce access, groups, and permission sets across accounts |
| AWS CloudFormation StackSets | Deploy and maintain supported baseline resources across accounts/Regions |
| AWS Service Catalog / Account Factory | Standardized self-service AWS account provisioning |
| AWS CloudTrail | Records supported AWS API activity for auditing |
| AWS Config | Evaluates resource configurations and compliance rules |
| Amazon CloudWatch / Amazon SNS | Optional monitoring, metrics, alarms, and notifications |

### Identity and access
- Configure **IAM Identity Center** with its identity store or a supported external identity provider/directory.
- Use groups and permission sets to provide job-based access to accounts.
- Keep management-account privileges limited and protect privileged and root access with MFA.
- Review access assignments periodically; identity federation and permission-set design require configuration.

## 5. Governance Controls (Formerly Called Guardrails)

AWS Control Tower uses the term **controls**. Older material may call them **guardrails**.

| Type | Behavior | Typical mechanism | Example |
|---|---|---|---|
| Preventive | Blocks disallowed operations | Service Control Policies (SCPs), and other supported policy mechanisms | Deny changes to protected logging configuration |
| Detective | Evaluates and reports noncompliant resources | AWS Config rules | Identify S3 buckets with public-access exposure |
| Proactive | Checks supported resources before provisioning | AWS CloudFormation hooks | Reject a noncompliant resource configuration during supported CloudFormation deployment |

Control guidance classifications include **mandatory**, **strongly recommended**, and **elective**. Availability, applicability, and implementation vary by control and Region. Not every detective finding is remediated automatically: remediation needs a separate supported workflow.

### Control examples

| Goal | Example requirement | Practical approach |
|---|---|---|
| Identity security | Protect root access with MFA | Root-account security practices and relevant detective checks |
| Data security | Block unintended public S3 access | S3 Block Public Access plus relevant controls |
| Network security | Avoid unrestricted RDP (TCP 3389) | Config/security-group checks and remediation |
| Auditability | Preserve CloudTrail and Config | Mandatory baselines plus protective policies |
| Monitoring | Alert on security-relevant changes | CloudWatch alarms, EventBridge, SNS as appropriate |
| Encryption | Require encryption for EBS volumes | Relevant detective/proactive controls and EBS encryption defaults |
| Drift | Protect Control Tower-managed resources | Mandatory controls and drift monitoring |
| Data residency | Restrict unapproved Regions | Supported Region-deny controls, with documented exceptions |

**Important:** A control is not a guarantee of regulatory compliance. Map selected controls to the organization's actual obligations and verify coverage.

## 6. SCPs vs IAM Policies

| SCP | IAM identity policy |
|---|---|
| Sets a permissions ceiling for principals in member accounts | Grants or denies permissions to IAM users/roles |
| Can be attached to organization root, OU, or member account | Attached to identities |
| Does **not** grant permissions | Can grant permissions |
| Does not restrict the management account or service-linked roles | Applies within the IAM authorization model |

An explicit deny takes precedence. Test restrictive SCPs in a non-production OU before wider rollout, especially Region restrictions and exceptions for global services.

## 7. Account Factory and Self-Service Provisioning

**Account Factory** standardizes creation of AWS accounts under the landing zone.

1. A Control Tower administrator configures account provisioning options and approved OUs.
2. Account Factory exposes the account product through **AWS Service Catalog** (or supported programmatic workflows).
3. Authorized users request an account with account name, unique email, OU, and other required parameters.
4. AWS creates and enrolls the account and applies the applicable baseline and controls.
5. Administrators verify governance, assign access through IAM Identity Center, and apply any additional network/security customizations.

**Service Catalog model:** Administrators publish and govern products through portfolios and entitlements; authorized end users can provision only products they are allowed to use. For richer account customizations, consider **Account Factory for Terraform (AFT)** or supported landing-zone customization patterns.

### Example
A team requests `payments-prod` in the Production OU. Account Factory creates the member account, registers it under governance, and applies applicable baseline controls. Separate automation may then deploy VPCs, tagging standards, budgets, and workload-specific security services.

## 8. Deployment Runbook

### Prerequisites
- Identify the management account and confirm AWS Organizations/Control Tower prerequisites.
- Select the home Region and governed Regions based on service availability and business needs.
- Prepare unique email addresses for Log Archive and Audit accounts.
- Decide OU hierarchy, identity source, logging retention, encryption, and access model.
- Review existing Organizations, CloudTrail, Config, and account resources before enrolling an established environment.

### Implementation
1. Open **AWS Control Tower** in the intended management account.
2. Review landing-zone settings, governed Regions, and account details.
3. Configure or confirm IAM Identity Center and the core accounts.
4. Deploy the landing zone and verify setup status.
5. Create/register workload OUs and enroll existing accounts as appropriate.
6. Enable additional strongly recommended/elective controls by OU after testing.
7. Configure Account Factory and provision a pilot account.
8. Validate log delivery, cross-account audit access, identity assignments, control status, and drift.
9. Add network, backup, cost, vulnerability-management, and incident-response controls through separate automation as needed.

### Post-deployment validation checklist
- [ ] Landing zone reports healthy status.
- [ ] Log Archive and Audit accounts are correctly configured.
- [ ] Organization trails and Config collection are operating in governed accounts/Regions.
- [ ] IAM Identity Center access uses least-privilege permission sets.
- [ ] Required OUs and accounts are registered/enrolled.
- [ ] Mandatory controls are in place; selected additional controls are enabled.
- [ ] Pilot account provisioning succeeds and baseline resources are present.
- [ ] Drift and noncompliance are visible and have named response owners.
- [ ] Log retention, encryption, backup, budget, and data-residency requirements are validated separately.

## 9. Operating Model

| Activity | Recommended owner | Frequency / trigger |
|---|---|---|
| Account provisioning and enrollment | Cloud platform team | Per request |
| Control review and OU policy changes | Cloud security + platform | Before changes and periodically |
| Drift and compliance triage | Cloud security operations | Continuous alerts; regular review |
| Identity assignments and access reviews | IAM team | Joiner/mover/leaver events and periodic review |
| Landing-zone upgrades | Cloud platform team | On supported release/update cycle |
| Log retention and audit evidence | Security/compliance | According to policy |

For integration at scale, use approved security, ITSM, and observability products through supported AWS APIs, EventBridge events, account baselines, and infrastructure-as-code pipelines. Test third-party integrations against Control Tower-managed resources to avoid drift.

## 10. Interview and Scenario Questions

**Q1. Why use separate AWS accounts instead of separate VPCs?**  
Accounts create stronger administrative, IAM, quota, billing, and governance boundaries; VPCs mainly isolate networking.

**Q2. How would you govern 50 or 100 AWS accounts?**  
Establish a Control Tower landing zone, group accounts by OU, enroll existing accounts, apply appropriate controls, centralize logs and access, and continuously review compliance and drift.

**Q3. How do you prevent EC2 deployment in unapproved Regions?**  
Apply a supported Region-deny preventive control or carefully tested SCP to the relevant OU, considering global-service exceptions.

**Q4. How do you find publicly accessible S3 buckets?**  
Enable applicable detective controls/AWS Config evaluations, inspect noncompliant resources, and remediate with S3 Block Public Access and policy changes.

**Q5. How do you stop users from disabling CloudTrail?**  
Use mandatory baseline protections and applicable preventive policies. Test that unauthorized actions such as `cloudtrail:StopLogging` and `cloudtrail:DeleteTrail` are denied in governed member accounts.

**Q6. How do you provision a compliant new account?**  
Use Account Factory, select the approved OU, provision the account, verify baseline and controls, then assign access and workload-specific configurations.

**Q7. What is the difference between AWS Organizations and Control Tower?**  
Organizations provides the underlying account/OU/policy foundation; Control Tower orchestrates a governed landing zone, account provisioning, controls, and visibility.

**Q8. Do detective controls automatically fix violations?**  
No. They detect/report noncompliance. Automatic remediation requires an additional supported automation workflow.

## 11. Key Takeaways

- **Landing zone:** Secure multi-account foundation.
- **AWS Organizations:** Account hierarchy and centralized policy management.
- **IAM Identity Center:** Central workforce access.
- **Log Archive / Audit accounts:** Central logging and security review.
- **Controls:** Preventive, detective, and proactive governance.
- **Account Factory:** Governed account provisioning and self-service.
- **Continuous operations:** Monitor drift, remediate findings, review access, and maintain the landing zone.

## 12. Official AWS References

- [AWS Control Tower overview](https://aws.amazon.com/controltower/)
- [AWS Control Tower User Guide](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html)
- [AWS Control Tower Controls Reference](https://docs.aws.amazon.com/controltower/latest/controlreference/controls-reference.html)
- [AWS Organizations documentation](https://docs.aws.amazon.com/organizations/)
- [AWS landing zone guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/migration-aws-environment/understanding-landing-zones.html)

---
*Consolidated and updated from the supplied AWS Control Tower notes. Product features and control availability should be checked against AWS documentation before implementation.*
