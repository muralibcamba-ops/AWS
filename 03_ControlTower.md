# AWS Control Tower, Organizations, SCP, IAM & Guardrails
## Cloud IaaS Quick-Prep and Implementation Guide

> **Purpose:** Consolidated study notes for Cloud Engineer / AWS IaaS s. Retains the original landing-zone, governance, account factory, IAM, SCP and migration concepts while correcting older terminology and procedures. **Review date:** January 2027. Verify control availability and prerequisites before production use.

## 1. 60-second  answer

**AWS Control Tower** is an AWS-managed service that helps establish and govern a **multi-account landing zone** using AWS Organizations, IAM Identity Center, account baselines and governance controls. It standardizes account provisioning through **Account Factory**, separates security functions into **Log Archive** and **Audit** accounts, and provides visibility into governance and drift. It is **not** a replacement for IAM permissions, workload security, network design or compliance assessment.

**Remember:** **Enable → Provision → Operate**.
- **Enable:** Configure landing zone, organization structure, identity, core accounts, logging and mandatory controls.
- **Provision:** Register OUs, enroll existing accounts or create new accounts through Account Factory.
- **Operate:** Review drift/compliance, manage access, update controls, investigate findings and maintain account baselines.

AWS markets initial multi-account setup as possible in **under 30 minutes**; real deployments can take longer because of prerequisites, account enrollment, Regions and customizations. Its public product page describes **750+ preconfigured controls**; the available catalog evolves. [AWS Control Tower](https://aws.amazon.com/controltower/).

### Why use it?
1. Establish a standardized, secure, scalable multi-account foundation with fewer manual steps.
2. Separate production, development, sandbox, security and shared services into accounts.
3. Centralize governance policy, identity access and audit evidence.
4. Automate compliant account provisioning and controlled self-service.
5. Improve continuous visibility, detect drift and enforce approved controls.
6. Support Region restrictions and data-residency policy where service behavior permits.
7. Integrate approved security, ITSM and observability tooling at scale.

**Use cases:** rapid application deployment, consistent account baselines, regulated workload segmentation, controlled self-service and enterprise-wide security visibility.

## 2. Architecture: landing zone and organizational units

```mermaid
flowchart TB
  M[Management account: Control Tower] --> O[AWS Organizations]
  M --> I[IAM Identity Center]
  M --> F[Account Factory / Service Catalog]
  M --> S[CloudFormation StackSets / baselines]
  O --> SEC[Security OU]
  O --> WORK[Workloads OU]
  SEC --> L[Log Archive account]
  SEC --> A[Audit account]
  WORK --> P[Production account]
  WORK --> D[Development account]
  WORK --> T[Sandbox / Test account]
  F -. provision .-> P
  F -. provision .-> D
  S -. baseline .-> P
  S -. baseline .-> D
  P -. logs .-> L
  D -. logs .-> L
  A -. audit access .-> P
  A -. audit access .-> D
```

| Component | Purpose |  distinction |
|---|---|---|
| **Management account** | Owns AWS Organizations and Control Tower administration | Keep business workloads out; SCPs do not restrict management-account principals |
| **AWS Organizations** | Account hierarchy, OUs, organization policies and consolidated billing | Underlying account/policy service, not a complete landing zone |
| **Security OU** | Typically groups shared security accounts | OU structure is designed around governance needs |
| **Log Archive account** | Central collection/storage for configured audit and configuration logs | Log retention and encryption still need explicit validation |
| **Audit account** | Cross-account security and compliance access | Separate from log storage |
| **Workload OUs** | Group production/non-production/sandbox accounts | Controls can be applied at OU scope |
| **Account baseline** | Control Tower-managed roles, logging/configuration and other resources | Enrollment can conflict with existing resources |
| **Network baseline** | VPCs, subnets, routing, DNS, hybrid connectivity | Enterprise networking is **not automatically complete** just because Control Tower is enabled |
| **StackSets** | Deploy baseline resources across accounts and Regions | Changes to managed stacks can cause drift |

**Account vs VPC:** Accounts provide administrative, IAM, quota, billing and governance boundaries. VPCs provide network isolation within accounts. For sensitive environments, prefer separate accounts, not just separate VPCs.

## 3. IAM Identity Center and IAM: centralized access

- **IAM Identity Center** (formerly AWS SSO) provides workforce access to multiple AWS accounts using an identity store or supported external identity provider/directory.
- Create groups such as `Platform-Admins`, `Security-Auditors`, `Developers`, and `ReadOnly` and assign **permission sets** to groups/accounts.
- Permission sets create/manage account-side roles for authorized workforce access; users still need appropriate assignments.
- Integrate with a supported directory or federation approach if needed; an on-premises Active Directory connection is **not automatic**.
- Apply least privilege, MFA, privileged-access reviews and joiner/mover/leaver controls.
- IAM identity policies grant/deny permissions to users and roles; resource policies govern access to supported resources. IAM is **not** the same as an SCP.

** example:** A developer can be assigned `DeveloperAccess` in a dev account and `ReadOnly` in production through Identity Center permission sets, subject to IAM and organization policy evaluation.

## 4. Controls / guardrails

**Guardrail** is the older term; AWS now generally uses **control**. Controls express governance intentions in plain language and can be applied to OUs.

| Type | What it does | Typical mechanism | Example |
|---|---|---|---|
| **Preventive** | Blocks prohibited actions | AWS Organizations **SCP**, **RCP**, or supported declarative policies | Deny changes to protected logging configuration |
| **Detective** | Evaluates existing resources and reports violations | **AWS Config** rules; integrated controls where supported | Detect publicly exposed S3 buckets |
| **Proactive** | Checks supported resources **before** provisioning | **CloudFormation hooks** | Reject a noncompliant CloudFormation resource |

**Guidance labels:** mandatory, strongly recommended, elective. These are *recommendations/requirements for control selection*, not the same as behavior types. Control applicability, Regions and implementation vary. **Detective ≠ automatic remediation.** Remediation requires an additional supported workflow, such as EventBridge + Lambda or Systems Manager Automation.

### Common guardrail scenarios

| Goal | Example control/design | Caveat |
|---|---|---|
| Root account protection | Require MFA, minimize root use, monitor root activity, and use relevant controls. | A single SCP does not solve every root-security requirement; SCPs do not restrict the management account. |
| Prevent public S3 access | Enable S3 Block Public Access and applicable preventive/detective controls. | Check account- and bucket-level settings, policies, and documented exceptions. |
| Avoid open RDP/SSH | Detect or prevent security-group rules exposing TCP `3389` or `22` to `0.0.0.0/0` and `::/0`. | Detection alone does not close ports; legitimate exceptions need approval. |
| **Deny Default VPC Usage** | Deny `ec2:CreateDefaultVpc` and `ec2:CreateDefaultSubnet` with an SCP; restrict deployments to approved custom VPCs. | This does not automatically block use of existing default VPCs; use supported VPC/subnet-specific authorization, inventory and monitoring. |
| Preserve CloudTrail / AWS Config | Protect logging baselines with relevant controls and deny tampering with audit services. | Existing trails can cause duplication or cost; check service-role exceptions. |
| Protect monitoring and security tooling | Restrict unauthorized disabling or modification of CloudWatch, GuardDuty, Security Hub, Config and CloudTrail. | Use supported actions and exceptions; test service integrations. |
| Require EBS encryption | Enable EBS encryption by default and applicable detective/proactive controls. | Check regional settings, KMS key access and deployment paths. |
| Restrict AWS Regions | Apply tested Region-deny controls or SCPs at the appropriate OU. | Global services, required operations and data-residency exceptions need analysis. |
| Drift | Monitor Control Tower-managed baselines and repair through supported workflows. | Do not manually overwrite managed resources without assessing impact. |
| **Deny public EC2 AMIs and snapshots** | Restrict public sharing of AMIs/snapshots using relevant EC2 controls and monitor sharing permissions. | Sharing mechanisms differ for AMIs, EBS snapshots and encrypted resources. |
| **Enforce mandatory resource tags** | Use AWS Organizations tag policies for standardization, plus supported IAM/SCP conditions for tag-on-create enforcement. | Tag policies alone do not guarantee that every resource has a required tag; support varies by service/action. |
| **Prevent disabling EBS encryption defaults** | Deny `ec2:DisableEbsEncryptionByDefault` in governed member accounts. | Existing unencrypted volumes require separate detection/remediation; KMS policies still matter. |
| **Prevent IAM privilege escalation** | Use least-privilege permission sets, permissions boundaries and targeted restrictions on risky IAM operations such as role/policy changes and `iam:PassRole`. | Broad denies can break deployment automation and AWS services; do not treat an SCP as a complete IAM design. |
| **Restrict unapproved instance types** | Use applicable `ec2:InstanceType` conditions or deployment policies to limit expensive/unsupported EC2 types. | Conditions apply only to supported API/resource contexts; consider Auto Scaling and launch templates. |
| **Require IMDSv2 on EC2** | Apply supported preventive policy conditions and AWS Config checks for instance metadata settings. | Check launch templates, AMIs, application compatibility and exceptions before rollout. |
| **Prevent internet-facing databases** | Detect RDS public accessibility and enforce private subnet/network design where supported. | RDS-specific controls and subnet/security-group rules are separate; a Config finding is not prevention. |
| **Protect backups from deletion** | Separate backup administration, apply AWS Backup policies and vault protections where appropriate, and restrict unauthorized deletion. | Backup policies do not by themselves guarantee recovery; test restore, retention and cross-account access. |
| **Control cross-account access** | Monitor IAM role trust policies and resource policies; restrict unintended external principals with applicable IAM, SCP/RCP and security controls. | Legitimate third-party access and AWS service principals require documented exceptions. |
| **Prevent public network exposure** | Apply VPC Block Public Access where appropriate, review internet gateways/routes, and detect public IP exposure. | A VPC-wide restriction can disrupt internet-facing workloads; test per account and Region. |
| **Standardize account provisioning** | Use Control Tower Account Factory and approved OUs, IAM Identity Center assignments and baseline checks. | Account Factory does not automatically deploy every workload network, budget or security integration. |
| **Control account departures** | Restrict unauthorized `organizations:LeaveOrganization` and account lifecycle operations where applicable. | Validate management-account and delegated-admin limitations; retain a documented break-glass process. |
| **Automate noncompliance response** | Route Config/Security Hub findings through EventBridge to approved Lambda or Systems Manager Automation remediation. | Detective controls do not remediate by themselves; ensure idempotency, approvals and rollback. |

## 5. AWS Organizations fundamentals

**Organization hierarchy:** Root → OU → nested OU (optional) → member account. OUs group accounts for common policy and governance. An account belongs to one OU at a time.

**Policy families:**
- **SCP:** principal-centric maximum-permissions guardrail for member accounts.
- **RCP:** resource-centric maximum-permissions guardrail for supported resources.
- **Declarative policies:** centrally govern supported AWS service configurations.
- **Tag policies:** standardize tag keys/values for supported resources.
- **Backup policies:** coordinate backup plans.

**SCP requirements:** AWS Organizations must have **all features** enabled, and the SCP policy type must be enabled. SCPs can attach at organization root, OU or member-account level. Test policies on a pilot OU before broad rollout.

## 6. SCP vs IAM: the  comparison

| Topic | Service Control Policy (SCP) | IAM policy |
|---|---|---|
| Scope | Organization root, OU, member account | IAM identity or supported resource |
| Primary function | Sets **maximum allowed permissions** | Grants or denies actions |
| Grants permissions? | **No** | Identity-based `Allow` can grant permissions, subject to all applicable policies |
| Can explicitly deny? | Yes | Yes |
| Applies to management-account principals? | **No** | Yes, as applicable |
| Restricts member-account root? | Generally yes, subject to documented exceptions | IAM identity policy is not attached to root |
| Service-linked roles? | SCPs do not restrict them | Service authorization is service-specific |
| Common use | Deny unapproved Regions or logging changes | Allow EC2 read-only or S3 access |

**Effective permission mental model:** The request must be allowed by applicable identity/resource policies **and** remain within the relevant organization-policy ceilings; an applicable **explicit Deny wins**. Additional policy layers and AWS exceptions can affect the final evaluation.

**SCP inheritance:** Under an allow-list strategy, an allowed action needs an applicable `Allow` at **every level** from root through OU/account. Under a deny-list strategy, a `Deny` at **any level** blocks the action. `FullAWSAccess` is commonly retained as the broad baseline while targeted Deny policies are added; removing it without replacement can lock out member-account actions.

### Example SCP: deny stopping or deleting CloudTrail trails

> **Illustrative only.** Test with your organization's Control Tower baselines, service roles and exceptions before use. Do not replace mandatory Control Tower policies.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyCloudTrailTampering",
      "Effect": "Deny",
      "Action": ["cloudtrail:StopLogging", "cloudtrail:DeleteTrail"],
      "Resource": "*"
    }
  ]
}
```

**Scenario:** An IAM role has `AdministratorAccess`, but an OU SCP explicitly denies `cloudtrail:StopLogging`. The operation is denied. Conversely, an SCP allowing `ec2:*` does **not** itself grant an IAM principal EC2 access.

**Root-user caveat:** The original notes' blanket instruction “deny root user access” needs careful interpretation. SCPs can restrict many actions by the member-account root user, but the management-account root is not subject to SCPs, and some tasks/exceptions require special handling. Prefer strong root credential protection, MFA and least use, with policies validated against AWS guidance.

## 7. Account Factory and Service Catalog

**Account Factory** standardizes AWS account provisioning and governance:
1. Administrator configures approved OUs and Account Factory settings.
2. Authorized users request an account through **AWS Service Catalog** or supported automation.
3. Specify account name, unique email, OU and required parameters.
4. Control Tower provisions/enrolls the account and deploys applicable baselines and controls.
5. Assign IAM Identity Center access and deploy additional network, tagging, budget and workload-specific controls.
6. Verify account status, baseline health and log collection.

**Service Catalog:** Administrators publish governed products to portfolios; end users can access products for which they are entitled. **AFT (Account Factory for Terraform)** can support richer Terraform-based account customizations where appropriate.

**Example:** Provision `payments-prod` under a Production OU. Account Factory creates the governed account; separate infrastructure automation deploys the application VPC, private subnets, backups, monitoring and budgets.

## 8. Deploy a landing zone: operational runbook

### Prerequisites
- Confirm AWS Organizations configuration, management account and required permissions.
- Decide home Region, governed Regions and Region-deny policy.
- Prepare unique email addresses for Audit and Log Archive accounts.
- Plan OU hierarchy, identity source, access model, retention, encryption and incident response.
- Inventory existing CloudTrail, AWS Config, VPCs and StackSets to prevent conflicts.
- Assess pricing, quotas and service availability; initial setup time is not guaranteed.

### Steps
1. Open AWS Control Tower from the intended management account.
2. Configure landing-zone settings and core accounts.
3. Set up or connect IAM Identity Center.
4. Deploy landing zone and verify status.
5. Create/register workload OUs and enroll eligible existing accounts.
6. Enable additional controls at the appropriate OU after pilot testing.
7. Configure Account Factory; provision one pilot account.
8. Validate logging, identity assignments, control status, account baselines and drift.
9. Add enterprise network, backup, cost, security and third-party integrations separately.

### Post-deployment checklist
- [ ] Landing zone healthy; governed Regions correct.
- [ ] Audit and Log Archive accounts configured.
- [ ] Required organization logging and AWS Config recording verified.
- [ ] IAM Identity Center access follows least privilege.
- [ ] OUs/accounts registered and enrolled successfully.
- [ ] Mandatory controls present; selected controls tested.
- [ ] Account Factory pilot account provisions successfully.
- [ ] Monitoring, remediation ownership, retention and cost alerts established.
- [ ] Drift, duplicate CloudTrail trails and existing AWS Config conflicts reviewed.

## 9. Moving existing AWS accounts into Control Tower — corrected procedure

**Important correction to older notes:** If an existing account is **already in the same AWS Organization**, do **not** routinely make it leave the organization and re-invite it. Control Tower supports enrolling accounts in the existing organization and registering existing OUs.

### A. Existing account in the same organization
1. Identify its current OU, enrollment status and target registered OU.
2. Review prerequisites: trusted access, account role requirements, AWS Config resources, existing CloudTrail trails and conflicting baseline resources.
3. For applicable manual enrollment, prepare the `AWSControlTowerExecution` role with required trust/permissions; this may be handled automatically for supported auto-enrollment or Register OU workflows.
4. Enroll the account into a registered OU **or** register its existing OU to bring multiple accounts under governance.
5. Verify baseline StackSets, Config, controls, identity assignments and log delivery.

### B. Account in another AWS Organization or standalone
1. Plan a controlled organization migration with owners and downtime/impact review.
2. Assess billing, delegated administrators, organization policies, identity, security services and account-leaving prerequisites.
3. Use the supported AWS Organizations invitation/acceptance and membership workflow to bring it into the target organization.
4. Once eligible, complete Control Tower enrollment into a governed OU.
5. Revalidate logging, controls, access and cost management.

**Never treat “leave org → invite → accept” as a universal Control Tower enrollment requirement.** Also, registering an OU can partially succeed if some accounts fail prerequisites; investigate and re-register after correction.

## 10. Continuous operations and integrations

| Activity | Typical owner | Trigger |
|---|---|---|
| Provision/enroll accounts | Cloud platform team | New workload/team |
| OU and control changes | Cloud security + platform | Change approval |
| Drift/compliance review | Security operations | Continuous / periodic |
| Identity access reviews | IAM team | Joiner/mover/leaver and scheduled reviews |
| Landing-zone upgrades | Cloud platform | Supported update cycle |
| Log retention and evidence | Security/compliance | Policy schedule |
| Third-party integrations | Platform/observability/ITSM | New integration or baseline change |

Use supported AWS APIs, EventBridge, infrastructure as code and approved integrations. Avoid editing Control Tower-managed resources manually; uncoordinated edits can cause drift.

## 11.  Q&A: short answers

**Q1. AWS Control Tower vs AWS Organizations?**  Organizations manages account hierarchy, policies and billing; Control Tower orchestrates landing-zone setup, account governance, baselines, controls and Account Factory.

**Q2. What is a landing zone?**  A preconfigured multi-account foundation for identity, governance, logging and account organization; not a complete workload/network design.

**Q3. Why multiple accounts instead of one account with multiple VPCs?**  Stronger security, IAM, billing, quota and operational boundaries.

**Q4. What are preventive, detective and proactive controls?**  Preventive blocks; detective identifies/reports; proactive checks supported CloudFormation resources before provisioning.

**Q5. Is a detective control self-remediating?**  No. Add a remediation workflow separately.

**Q6. Does an SCP grant access?**  No. It limits maximum permissions. IAM or resource policies must grant access.

**Q7. Can an IAM Administrator bypass an SCP Deny?**  No, not for a principal subject to the SCP.

**Q8. Does an SCP affect the management account?**  No. This is a major reason to protect the management account and avoid workload deployment there.

**Q9. What is the difference between an SCP and RCP?**  SCP is principal-centric; RCP is resource-centric.

**Q10. How do you restrict EC2 deployments to approved Regions?**  Apply a tested Region restriction control/SCP to the relevant OU, with global-service and required-service exceptions.

**Q11. How do you protect CloudTrail?**  Use baseline protections and appropriate preventive policies, central logging, monitoring and audit review.

**Q12. What is Account Factory?**  Governed, standardized creation of AWS accounts through Service Catalog or supported automation.

**Q13. What does Log Archive do?**  Centralizes configured logs and audit evidence; retention/encryption must be checked.

**Q14. What does Audit account do?**  Enables designated security teams to inspect member accounts using configured cross-account access.

**Q15. How do you onboard 100 existing accounts?**  Assess prerequisites, register eligible OUs or enroll accounts, handle failures, validate controls/logs and stage changes.

**Q16. What causes enrollment failure?**  Existing AWS Config resources, missing roles/trust, unsupported configuration, OU state or baseline conflicts.

**Q17. What is drift?**  An unexpected change to Control Tower-managed configurations/resources relative to their governed baseline.

**Q18. Can Control Tower replace Security Hub or GuardDuty?**  No. It complements detection and security services through governance and integrations.

**Q19. Can it automatically deploy an enterprise hybrid network?**  No. Network baselines, Direct Connect, VPN, DNS and routing require separate design/automation.

**Q20. How do you demonstrate production readiness?**  Pilot OU, documented IAM/control design, enrollment tests, log validation, alerting, rollback, cost review and operational ownership.

### Real-world questions and model answers

**1. A developer has `AdministratorAccess` but must not use the default VPC. How do you enforce this?**  Apply an OU-scoped SCP denying default VPC/subnet creation, inventory existing default VPCs, and use supported VPC/subnet-specific permissions to restrict launches to approved custom VPCs. Test EC2, Auto Scaling, load balancers and other relevant services. An SCP does not automatically detect whether any arbitrary VPC is the default.

**2. A developer creates a security group allowing SSH from anywhere. What would you do?**  Detect exposure using AWS Config or Security Hub, notify the owner, and remediate through an approved workflow. For preventive enforcement, assess service-specific policy conditions and infrastructure-as-code checks. Include IPv6 (`::/0`) as well as IPv4.

**3. A production EC2 instance is launched without mandatory tags. Can tag policies alone stop it?**  Not universally. Tag policies standardize supported tag values/case; use IAM/SCP tag-on-create conditions where supported and detective checks for gaps.

**4. A developer with administrator permissions tries to stop CloudTrail. Will an SCP work?**  A targeted SCP explicit Deny can block a covered member-account principal despite IAM `AdministratorAccess`. Validate service-linked roles, the management account and Control Tower-managed trails separately.

**5. How would you enforce encrypted EBS volumes across 50 accounts?**  Enable encryption defaults per governed Region, protect settings against disabling, check KMS permissions, and detect existing unencrypted volumes. Use a controlled remediation plan rather than blindly changing production disks.

**6. A team wants to deploy only in `ap-south-1`. How do you restrict other Regions?**  Use an approved Region restriction control/SCP on the OU, test global-service exceptions and verify data-residency requirements separately. Monitor denied actions after rollout.

**7. How do you prevent privilege escalation through `iam:PassRole`?**  Limit which roles developers may pass and to which services, use least-privilege permission sets and permissions boundaries, and test deployment pipelines. Do not apply a blanket deny without reviewing legitimate service workflows.

**8. AWS Config reports a publicly accessible RDS database. Does Control Tower fix it automatically?**  No. Confirm exposure, owner and dependencies, then modify RDS/network settings through approved remediation. Recheck compliance afterward.

**9. How would you onboard 100 existing AWS accounts safely?**  Inventory current OUs, IAM roles, AWS Config and CloudTrail resources; register eligible OUs or enroll accounts into governed OUs in stages; verify baselines, controls, identity and log delivery. Accounts already in the same AWS Organization generally should not leave and rejoin solely for enrollment.

**10. A Control Tower-managed resource was manually modified. What is your response?**  Identify drift, assess impact, use supported Control Tower repair/update procedures, validate baseline health, and prevent recurrence through change controls.

**11. What is the difference between preventive and detective guardrails?**  Preventive blocks an action; detective reports a violation. Proactive controls check supported CloudFormation resources before provisioning. Automated remediation is an additional workflow.

**12. Why use multiple accounts rather than one account with many VPCs?**  Accounts establish stronger IAM, governance, billing, quota and administrative boundaries; VPCs mainly provide network segmentation.

## 12. Scenario drills (practice explaining aloud)

### Scenario A: A developer tries to disable CloudTrail
1. Identify caller/account/OU and the applicable SCP or control.
2. Explain that an explicit deny can override IAM `AdministratorAccess`.
3. Check CloudTrail event and relevant control status.
4. Confirm protected logging remains active and investigate attempted change.

### Scenario B: A public S3 bucket appears in an audit
1. Detect through applicable AWS Config/Control Tower detective control.
2. Determine exposure, data classification and legitimate exceptions.
3. Remediate via S3 Block Public Access/bucket policy with change approval.
4. Re-evaluate compliance; add prevention if appropriate.

### Scenario C: New project needs AWS accounts
1. Choose OU based on environment and security requirements.
2. Provision with Account Factory.
3. Assign Identity Center groups/permission sets.
4. Verify baselines, controls, CloudTrail/Config, tags and budgets.

### Scenario D: Existing account has AWS Config enabled
1. Do **not** blindly delete Config resources.
2. Check supported Control Tower enrollment procedure for existing Config resources.
3. Plan migration/conflict resolution and preserve audit requirements.
4. Enroll, then validate Config recording and rules.

### Scenario E: Restrict workloads to India Region
1. Confirm business/data-residency requirements and supported services.
2. Design OU-scoped Region restrictions with global-service exceptions.
3. Pilot, test, monitor denied API actions and document exceptions.
4. Do not claim Region restrictions alone establish legal compliance.

## 13. Quick memory sheet

- **Control Tower = landing zone + governed account lifecycle.**
- **Organizations = hierarchy + policies + consolidated billing.**
- **IAM Identity Center = workforce SSO + permission sets.**
- **IAM = grants/denies permissions; SCP = ceiling, never grants.**
- **Preventive = block; Detective = find; Proactive = check before provision.**
- **Log Archive = logs; Audit = security access.**
- **Account Factory = standardized account provisioning.**
- **StackSets = baseline deployments; unmanaged changes may cause drift.**
- **Existing account in same org = enroll/register OU, not automatically leave/reinvite.**
- **Governance controls ≠ automatic regulatory compliance.**

## 14. Official references and further reading

1. [AWS Control Tower product overview](https://aws.amazon.com/controltower/)
2. [AWS Control Tower User Guide](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html)
3. [Control behavior and guidance](https://docs.aws.amazon.com/controltower/latest/controlreference/control-behavior.html)
4. [Control Catalog](https://docs.aws.amazon.com/controltower/latest/controlreference/controls-reference.html)
5. [AWS Organizations SCPs](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
6. [SCP evaluation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_evaluation.html)
7. [SCPs and RCPs](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_authorization_policies.html)
8. [Enroll existing account](https://docs.aws.amazon.com/controltower/latest/userguide/enroll-account.html)
9. [Enrollment prerequisites](https://docs.aws.amazon.com/controltower/latest/userguide/enrollment-prerequisites.html)
10. [Register existing OU](https://docs.aws.amazon.com/controltower/latest/userguide/importing-existing.html)
11. [Management account best practices](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_best-practices_mgmt-acct.html)

---
**Editorial notes:** This is a consolidated revision of the supplied `03_ControlTower (1).md` and additional notes. The original broken Mermaid identifiers were repaired. Older terms (“AWS SSO”, “guardrails”, “master account”) are mapped to **IAM Identity Center**, **controls**, and **management account**. Claims that all preventive controls are SCP-only, detective findings self-remediate, or existing accounts must always leave their organization have been corrected. AWS product features change, so verify service documentation for actual deployments.
