# AWS Control Tower – Landing Zone, Multi-Account Governance & Security

## 1. What is AWS Control Tower?

AWS Control Tower is a fully managed service that helps organizations set up and govern a secure, well-architected, multi-account AWS environment.

It automates the creation of an **AWS Landing Zone** using AWS best practices for account structure, security, access management, and governance.

It uses AWS Organizations and other AWS services to centrally manage multiple AWS accounts.

### Why do we need AWS Control Tower?

Consider an organization that has multiple projects and environments:

- Production
- Development
- Testing
- Shared Services
- Security
- Sandbox / POC

Managing security, permissions, logging, networking, and compliance individually across all these accounts can become difficult.

AWS Control Tower provides a centralized approach to:

- Create and manage multiple AWS accounts.
- Apply common security policies.
- Enforce governance and compliance.
- Monitor account compliance through a central dashboard.
- Provision new accounts using Account Factory.
- Maintain a secure and scalable AWS environment.

**Interview point:** AWS Control Tower helps establish a governed multi-account AWS environment without manually configuring all the foundational services and controls.

---

## 2. What is an AWS Landing Zone?

An AWS Landing Zone is a well-architected, secure, and scalable multi-account AWS environment that acts as the foundation for deploying applications and workloads.

It provides a standard structure for:

- AWS account organization.
- Networking.
- Security.
- Identity and access management.
- Logging and monitoring.
- Governance and compliance.

### Why is a Landing Zone required?

Without a Landing Zone, organizations may need to configure the following separately for every AWS account:

- AWS Organizations.
- CloudTrail and centralized logging.
- IAM access and permissions.
- Security policies.
- Network connectivity.
- Compliance monitoring.

A Landing Zone provides a controlled foundation so teams can deploy applications without repeatedly building these essential configurations.

### Benefits of a Landing Zone

1. **Improved security controls:** Apply different security policies to different workloads and environments.
2. **Centralized user management:** Manage user access across multiple AWS accounts.
3. **Data isolation:** Separate workloads into individual accounts to reduce the impact of security incidents.
4. **Improved visibility:** Monitor resource usage, ownership, and costs across accounts.
5. **Resource limitations:** Apply account-level governance and budget controls to prevent unnecessary resource consumption.
6. **Faster deployment:** Provide teams with preconfigured accounts and infrastructure.

---

## 3. AWS Control Tower vs Custom Landing Zone

There are two common approaches to establishing a Landing Zone.

| AWS Control Tower | Custom-built Landing Zone |
|---|---|
| AWS-managed service. | Built using AWS Organizations and other AWS services. |
| Provides predefined security controls and guardrails. | Organization designs and implements its own controls. |
| Provides centralized governance dashboard. | Organization builds its own monitoring and governance solution. |
| Account Factory provisions new accounts. | Custom automation provisions new accounts. |
| Less initial development effort. | Requires development and maintenance effort. |
| Customization is possible through supported extensions and Customizations for AWS Control Tower. | Greater flexibility over the complete architecture. |

**Interview point:** AWS Control Tower is generally preferred when an organization wants to establish a governed multi-account environment quickly using AWS-managed capabilities.

---

## 4. Core Components of AWS Control Tower

### 4.1 AWS Organizations

AWS Organizations is the foundation for managing multiple AWS accounts centrally.

It allows administrators to:

- Create new AWS accounts.
- Invite existing AWS accounts.
- Organize accounts into Organizational Units (OUs).
- Apply Service Control Policies (SCPs).
- Manage consolidated billing.

**Example OU structure:**

- Production OU
- Development OU
- Testing OU
- Security OU
- Shared Services OU
- Sandbox OU

### 4.2 Management Account

The Management Account is the central account used to manage the AWS Organization and configure AWS Control Tower.

It is responsible for organization-level administration and consolidated billing.

**Best practices:**

- Avoid running regular application workloads in the Management Account.
- Restrict administrative access using least-privilege principles.
- Monitor Management Account activity using CloudTrail.
- Use it primarily for organization and governance administration.

### 4.3 Core Accounts

AWS Control Tower establishes dedicated accounts for centralized governance and operations.

Common core accounts include:

**Log Archive Account**
- Centralized storage for logs from multiple AWS accounts.
- Stores audit and security-related logs.
- Helps maintain centralized visibility and investigation capabilities.

**Audit Account**
- Used by security and compliance teams to access and audit information across accounts.
- Supports centralized security monitoring and auditing.

**Important:** Control Tower provisions and manages these accounts as part of its Landing Zone configuration. The exact account structure depends on the Control Tower setup.

### 4.4 Account Factory

Account Factory is a feature of AWS Control Tower used to provision new AWS accounts with standardized configurations.

**Example:**

A company wants to create a new Production AWS account for a project.

Using Account Factory, administrators can provision the account with predefined configurations and governance controls.

Benefits:
- Standardized account creation.
- Faster onboarding of new projects.
- Consistent governance.
- Reduced manual configuration.
- Integration with the organization's account structure.

---

## 5. AWS Control Tower Guardrails

Guardrails are governance controls used to help maintain security and compliance across AWS accounts.

They define rules that prevent or detect activities that violate organizational policies.

There are two main types:

### 5.1 Preventive Guardrails

Preventive guardrails restrict actions that could violate organizational policies.

They are generally implemented using Service Control Policies (SCPs).

**Examples:**
- Prevent users from disabling CloudTrail.
- Restrict usage of unapproved AWS Regions.
- Prevent deletion of critical resources.
- Restrict access to certain AWS services.

**Example scenario:**

An organization wants to prevent developers from launching resources in unapproved AWS Regions.

A preventive guardrail can enforce a region restriction across selected accounts or OUs.

### 5.2 Detective Guardrails

Detective guardrails identify resources or configurations that do not comply with organizational policies.

They commonly use AWS Config rules to evaluate resource configurations.

**Examples:**
- Detect publicly accessible S3 buckets.
- Detect unencrypted EBS volumes.
- Identify security groups allowing unrestricted access.
- Detect non-compliant resource configurations.

**Example scenario:**

An organization wants to identify S3 buckets that allow public access.

A detective guardrail can identify non-compliant buckets and report their compliance status through the Control Tower dashboard.

### 5.3 Guardrail Guidance Levels

Control Tower guardrails are categorized by their guidance level:

| Guidance | Meaning |
|---|---|
| Mandatory | Required controls that are enabled by default as part of the applicable Control Tower setup. |
| Strongly Recommended | Recommended controls that organizations should consider enabling. |
| Elective | Optional controls that organizations can enable based on their requirements. |

**Note:** Guardrail availability and default enablement depend on the Control Tower version and landing zone configuration.

---

## 6. Service Control Policies (SCPs)

SCPs are organization-level policies used to define the maximum permissions available to IAM users and roles in member accounts.

They can be attached to:
- Root.
- Organizational Units (OUs).
- Individual AWS accounts.

### Important SCP points

- SCPs never grant permissions.
- SCPs define the maximum available permissions within member accounts.
- IAM policies must still grant the required permissions.
- SCPs support conditions.
- The default AWS Organizations policy is `FullAWSAccess`.
- Explicit Deny takes precedence over Allow.
- SCPs do not restrict permissions in the Management Account.
- SCPs do not restrict service-linked roles.

### Example: Prevent users from disabling CloudTrail

An organization wants to ensure that users cannot stop or delete CloudTrail trails.

An SCP can deny actions such as:

- `cloudtrail:StopLogging`
- `cloudtrail:DeleteTrail`

This prevents those actions in the affected member accounts, even when an IAM policy otherwise allows them.

**Important:** A production SCP should also consider other actions that could weaken logging or monitoring.

### SCP vs IAM Policy

| SCP | IAM Policy |
|---|---|
| Applied at the organization, OU, or account level. | Applied to IAM users, groups, and roles. |
| Defines the maximum permissions available in member accounts. | Grants or denies permissions to IAM identities. |
| Does not grant permissions. | Can grant permissions. |
| Provides centralized governance. | Controls identity-level access. |

**Interview point:** Effective permissions are determined by the applicable SCPs, IAM policies, permission boundaries, resource policies, and other authorization controls. An SCP does not override an explicit Deny.

---

## 7. AWS Control Tower – Reference Architecture

Consider a financial services organization operating multiple AWS accounts across Production, Development, Analytics, and Sandbox environments.

A possible account structure:

### Management Account
- Central organization administration.
- Control Tower administration.
- Consolidated billing.

### Core Accounts

**Security Account**
- Centralized security operations.
- Security monitoring and investigation.

**Log Archive Account**
- Centralized CloudTrail and other supported log storage.

**Shared Services Account**
- Common infrastructure and shared services.

**Network Account**
- Centralized network connectivity.
- Transit Gateway and shared network infrastructure.

### Workload Accounts

**Production OU**
- Production BU 1 account.
- Production BU 2 account.

**Development OU**
- Development BU 1 account.
- Development BU 2 account.

**Analytics OU**
- Analytics Production accounts.
- Analytics Beta accounts.

**Sandbox OU**
- Sandbox and POC accounts.

### Network Connectivity

The organization can use centralized networking to connect workload accounts and on-premises infrastructure.

Common services include:
- AWS Transit Gateway.
- AWS Direct Connect.
- VPCs in individual workload accounts.

**Example connectivity:**

Corporate Data Center → AWS Direct Connect → Transit Gateway → Workload VPCs.

This is an example enterprise architecture; AWS Control Tower does not automatically build every networking component shown.

---

## 8. Real-Time Scenario-Based Interview Questions

### Q1. Your organization has 50 AWS accounts across Production, Development, Testing, and Sandbox. Management wants centralized governance and security. How would you implement this?

**Answer:**

I would use AWS Control Tower to establish a centralized Landing Zone.

Implementation steps:

1. Set up AWS Control Tower in the designated Management Account.
2. Configure the AWS Organization and Landing Zone.
3. Create OUs based on environments such as Production, Development, Testing, and Sandbox.
4. Register or enroll existing accounts into the appropriate OUs.
5. Use Account Factory to provision new AWS accounts.
6. Configure preventive and detective guardrails.
7. Configure centralized logging using the Log Archive Account.
8. Use the Audit Account for centralized security and compliance access.
9. Configure IAM Identity Center for centralized user access.
10. Monitor account compliance through the Control Tower dashboard.

**Expected outcome:** Centralized governance, consistent security controls, improved visibility, and standardized account management.

### Q2. Developers are launching EC2 instances in unapproved AWS Regions. How would you prevent this?

**Answer:**

I would implement a preventive guardrail using an SCP.

Steps:

1. Identify the approved AWS Regions.
2. Configure a region restriction policy.
3. Apply the policy to the relevant OU.
4. Test the policy in a non-production account.
5. Verify that users cannot launch resources in restricted Regions.
6. Monitor policy effectiveness.

**Expected outcome:** Developers can use approved Regions while unauthorized Region usage is restricted.

### Q3. Your security team wants to identify publicly accessible S3 buckets across all AWS accounts. How would you implement this?

**Answer:**

I would use detective controls through AWS Control Tower.

Steps:

1. Enable the applicable detective guardrail.
2. Use AWS Config to evaluate S3 bucket configurations.
3. Monitor compliance results from the Control Tower dashboard.
4. Investigate non-compliant buckets.
5. Remediate public access using S3 Block Public Access and appropriate bucket policies.
6. Monitor the accounts continuously.

**Expected outcome:** Centralized visibility into S3 public-access compliance across the organization.

### Q4. A developer wants to disable CloudTrail in a Production account. How would you prevent this?

**Answer:**

I would apply a preventive guardrail using an SCP.

Steps:

1. Identify the Production OU.
2. Configure an SCP denying unauthorized CloudTrail management actions.
3. Attach the SCP to the Production OU.
4. Test the policy using a non-production account first.
5. Verify that users cannot stop or delete protected trails.
6. Monitor CloudTrail activity centrally.

**Expected outcome:** Centralized protection of audit logging across Production accounts.

### Q5. A new project team needs a separate AWS account. How would you provision it with standard security configurations?

**Answer:**

I would use AWS Control Tower Account Factory.

Steps:

1. Access Account Factory from the Control Tower console.
2. Provide the account name and required email address.
3. Select the appropriate OU.
4. Configure the required account parameters.
5. Provision the new account.
6. Verify that the account is enrolled and governed by the applicable controls.
7. Provide the project team with access through IAM Identity Center.

**Expected outcome:** A new AWS account is provisioned with standardized governance and access controls.

### Q6. Your organization wants to maintain separate Production and Development environments. Why would you use multiple AWS accounts instead of separate VPCs in one account?

**Answer:**

I would recommend separate AWS accounts for stronger isolation and independent governance.

Benefits:

- Separate security and IAM boundaries.
- Independent service quotas.
- Separate billing and cost visibility.
- Different SCPs and governance controls.
- Reduced impact if one environment is compromised.
- Independent resource management.

VPCs provide network isolation, but separate accounts provide an additional administrative and security boundary.

### Q7. How would you monitor compliance across 100 AWS accounts?

**Answer:**

I would use AWS Control Tower's centralized governance capabilities.

1. Enroll accounts into the Landing Zone.
2. Apply mandatory and recommended guardrails based on requirements.
3. Use preventive controls to restrict prohibited activities.
4. Use detective controls to identify non-compliant configurations.
5. Review compliance status through the Control Tower dashboard.
6. Investigate violations and remediate affected resources.
7. Periodically review and update the governance policies.

**Expected outcome:** Centralized compliance visibility and consistent governance across all accounts.

---

## 9. AWS Control Tower vs AWS Organizations

| AWS Organizations | AWS Control Tower |
|---|---|
| Account management service. | Managed multi-account governance service. |
| Creates and manages AWS accounts. | Establishes and governs a Landing Zone. |
| Supports OUs and SCPs. | Uses Organizations and other AWS services to implement governance. |
| Provides consolidated billing. | Supports centralized governance and account provisioning. |
| Does not provide the complete Control Tower Landing Zone experience. | Provides a centralized dashboard and Account Factory. |

**Interview point:** AWS Organizations provides the foundation for multi-account management, while AWS Control Tower simplifies the setup and governance of that environment.

---

## 10. Important Points to Remember

- AWS Control Tower is used to establish and govern a secure multi-account AWS environment.
- AWS Landing Zone is the foundation of a well-architected multi-account environment.
- AWS Organizations is the underlying account management service.
- Account Factory is used to provision new AWS accounts.
- SCPs are commonly used for preventive governance controls.
- AWS Config supports detective controls.
- Preventive guardrails restrict non-compliant actions.
- Detective guardrails identify non-compliant configurations.
- Log Archive Account stores centralized logs.
- Audit Account supports centralized security and compliance operations.
- IAM Identity Center provides centralized user access.
- AWS Control Tower provides a centralized dashboard for governance and compliance visibility.
- Use separate AWS accounts for Production, Development, Testing, and Sandbox workloads when appropriate.
- Test new controls in non-production accounts before applying them broadly.

## 11. Official AWS References

- AWS Control Tower: https://aws.amazon.com/controltower/
- AWS Control Tower Documentation: https://docs.aws.amazon.com/controltower/
- AWS Organizations: https://docs.aws.amazon.com/organizations/
- AWS Landing Zone Guidance: https://docs.aws.amazon.com/prescriptive-guidance/latest/migration-aws-environment/understanding-landing-zones.html
- AWS Landing Zone Architecture Blog: https://aws.amazon.com/blogs/apn/automating-security-governance-and-monitoring-in-aws-landing-zone-to-save-time-effort-and-cost/
