# AWS Organizations, SCP & IAM Identity Center (SSO) – Scenario-Based Interview Questions

**Target Roles:** Senior AWS SysAdmin | AWS Cloud Engineer | DevOps Engineer | SRE | Cloud Architect

---

## 1. AWS Organizations – Real-Time Scenarios

### Q1. Your company has 50 AWS accounts across Development, Testing, Staging, and Production. How would you manage them centrally?

**Answer:**

Use **AWS Organizations** to centrally manage multiple AWS accounts.

**Implementation:**
1. Create an AWS Organization using the Management Account.
2. Create Organizational Units (OUs):
   - Production
   - Development
   - Testing
   - Security
   - Shared Services
3. Move AWS accounts into their respective OUs.
4. Apply SCPs at the OU level to enforce security policies.
5. Use IAM Identity Center for centralized user access.
6. Enable centralized billing and consolidated billing.
7. Configure AWS CloudTrail organization trails for centralized auditing.

**Real-time benefit:**
- Centralized account management.
- Consistent security policies.
- Consolidated billing.
- Reduced administrative overhead.

### Q2. A developer accidentally creates resources in the Production account instead of Development. How would you prevent this?

**Answer:**

Use AWS Organizations with SCPs and IAM permissions.

**Implementation:**
1. Place Production accounts in a separate Production OU.
2. Restrict developer permissions through IAM Identity Center permission sets.
3. Apply SCPs to restrict unauthorized services and actions.
4. Allow production access only to approved engineering teams.
5. Enable CloudTrail to audit resource creation activities.

**Important:** SCPs define the maximum permissions available to principals in member accounts. They do not grant permissions by themselves.

### Q3. Your organization wants to prevent employees from leaving the AWS Organization or creating independent AWS accounts. How would you implement this?

**Answer:**

Use AWS Organizations SCPs.

Apply the following SCP to member accounts:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": [
        "organizations:LeaveOrganization",
        "account:CloseAccount"
      ],
      "Resource": "*"
    }
  ]
}
```

**Explanation:**
- Prevents member accounts from leaving the organization.
- Prevents account closure through the restricted API action.
- SCPs do not restrict actions performed by the organization's management account.

**Note:** Account creation is controlled through permissions in the management account. Do not confuse preventing account creation with preventing an existing member account from leaving.

### Q4. Your organization has multiple AWS accounts. The finance team wants one consolidated AWS bill. How would you achieve this?

**Answer:**

Use AWS Organizations with consolidated billing.

**Implementation:**
1. Create an AWS Organization.
2. Invite existing AWS accounts or create new member accounts.
3. Enable consolidated billing.
4. Use AWS Cost Explorer to analyze account-wise costs.
5. Use cost allocation tags to categorize spending.
6. Configure AWS Budgets for account-level and organization-level alerts.

**Benefits:**
- Single consolidated invoice.
- Centralized cost visibility.
- Potential volume discounts through combined usage.
- Easier cost allocation across business units.

### Q5. A member account administrator has AdministratorAccess, but cannot create an EC2 instance. What could be the reason?

**Answer:**

The most likely reason is an explicit Deny in an AWS Organizations SCP.

**Troubleshooting:**
1. Identify the AWS account and IAM principal.
2. Check the SCP attached to the account.
3. Check SCPs inherited from parent OUs and the organization root.
4. Look for explicit Deny statements affecting EC2 actions.
5. Check whether the required actions are allowed by applicable SCPs.
6. Review IAM policies, permission boundaries, and session policies.
7. Check the EC2 API error message and CloudTrail event.

**Important:**

Even if a user has `AdministratorAccess`, an SCP can restrict the maximum permissions available in a member account.

An SCP does not grant EC2 permissions. IAM policies must also allow the required actions.

### Q6. Your organization acquires another company that already has 20 AWS accounts. How would you integrate those accounts into your existing AWS Organization?

**Answer:**

Use AWS Organizations account invitation and acceptance.

**Implementation:**
1. Review the existing organization's account structure.
2. Identify the target AWS accounts.
3. Send invitations from the destination organization's management account.
4. Accept invitations from the source accounts.
5. Move accounts into the appropriate OUs.
6. Apply organization-level SCPs.
7. Configure IAM Identity Center access.
8. Validate CloudTrail, security monitoring, billing, and compliance integrations.

**Important considerations:**
- Review existing IAM users and roles.
- Check existing billing arrangements.
- Review service-linked roles and organization integrations.
- Ensure workloads are not affected by newly applied SCPs.

---

## 2. Service Control Policies (SCPs) – Real-Time Scenarios

### Q7. Your security team wants to prevent developers from disabling CloudTrail in any AWS account. How would you implement this?

**Answer:**

Create an SCP that explicitly denies CloudTrail disabling and deletion operations.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": [
        "cloudtrail:StopLogging",
        "cloudtrail:DeleteTrail",
        "cloudtrail:UpdateTrail"
      ],
      "Resource": "*"
    }
  ]
}
```

**Implementation:**
1. Open AWS Organizations.
2. Navigate to Policies → Service control policies.
3. Create the SCP.
4. Attach it to the required OU or accounts.
5. Test using a non-production account.
6. Verify the denied API operations through CloudTrail.

**Real-time benefit:** Prevents member-account principals from disabling or modifying protected CloudTrail configurations.

**Note:** This policy does not prevent every possible change to logging infrastructure. Protect related services and configuration paths separately.

### Q8. Your company wants to ensure that EC2 instances can only be launched in approved AWS regions. How would you enforce this?

**Answer:**

Use an SCP with the `aws:RequestedRegion` condition key.

Example: Allow EC2 operations only in `us-east-1` and `us-west-2` by explicitly denying other regions.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "ec2:*",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": [
            "us-east-1",
            "us-west-2"
          ]
        }
      }
    }
  ]
}
```

**Important considerations:**
- `aws:RequestedRegion` controls the endpoint region for an API request.
- Global services may require separate handling.
- Some services have cross-region dependencies.
- Test the policy before applying it organization-wide.

### Q9. A developer can create EC2 instances but should not be allowed to terminate production instances. How would you implement this?

**Answer:**

Apply an SCP to the Production OU that explicitly denies EC2 termination.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "ec2:TerminateInstances",
      "Resource": "*"
    }
  ]
}
```

**Implementation:**
1. Create a Production OU.
2. Move production accounts into the OU.
3. Create the SCP.
4. Attach the SCP to the Production OU.
5. Grant developers only the necessary IAM permissions.
6. Allow termination through an approved operational process or automation role.

**Result:** Member-account principals cannot terminate EC2 instances while the SCP applies, even if their IAM policy allows termination.

**Important:** An SCP Deny also affects administrator roles in those member accounts. Design exceptions carefully.

### Q10. Your security team wants to prevent public access to S3 buckets across all AWS accounts. Can SCPs enforce this?

**Answer:**

SCPs can restrict API operations that change S3 bucket public-access settings, but they do not directly inspect every bucket's effective public exposure.

**Recommended implementation:**
1. Use S3 Block Public Access at the account level.
2. Enforce organization-level controls where supported.
3. Use SCPs to deny unauthorized changes to account-level public-access settings.
4. Configure AWS Config rules to detect non-compliant buckets.
5. Use AWS Security Hub for centralized security findings.
6. Monitor changes through CloudTrail.

**Important:** S3 Block Public Access is the primary preventive control. SCPs provide an additional guardrail.

### Q11. An SCP is attached to an OU, but users in one member account can still perform the restricted action. How would you troubleshoot?

**Answer:**

Check the following:

1. Verify that the correct AWS account belongs to the intended OU.
2. Check whether the SCP is enabled in the organization.
3. Verify the SCP is attached to the correct OU or parent.
4. Check inherited SCPs from the root and parent OUs.
5. Check whether the SCP actually contains an explicit Deny or an applicable allow-list restriction.
6. Verify the action and resource match the policy.
7. Check condition keys and their values.
8. Confirm the test was performed in a member account, not the management account.
9. Review CloudTrail for the actual API call.

**Important:** SCPs do not apply to the management account. Also, SCPs do not restrict service-linked roles.

### Q12. Your organization wants to deny all AWS services by default and allow only approved services. How would you implement this?

**Answer:**

Use an allow-list SCP strategy.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:*",
        "s3:*",
        "rds:*",
        "cloudwatch:*",
        "logs:*"
      ],
      "Resource": "*"
    }
  ]
}
```

**Explanation:**
- Attach the policy at the organization root or appropriate OU.
- Only listed service actions remain within the SCP permission boundary.
- IAM policies must still grant the required permissions.

**Important:** SCP allow-list policies must be designed carefully because SCPs are inherited and intersect across the organization hierarchy. A child OU cannot override a restriction imposed by a parent SCP.

### Q13. A production administrator accidentally deletes a critical RDS database. How would you prevent this at the organization level?

**Answer:**

Use multiple preventive controls.

1. Apply SCP restrictions on unauthorized RDS deletion operations.
2. Enable RDS deletion protection.
3. Configure automated backups and retention.
4. Enable AWS Backup for centralized backup management.
5. Restrict administrative permissions through IAM Identity Center.
6. Monitor RDS deletion events through CloudTrail.
7. Configure alerts through EventBridge and SNS.

Example SCP:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": [
        "rds:DeleteDBInstance",
        "rds:DeleteDBCluster"
      ],
      "Resource": "*"
    }
  ]
}
```

**Note:** This is a broad restriction. It can also block approved administrators. Use a controlled break-glass process and test all required recovery and maintenance workflows.

### Q14. What is the difference between SCPs and IAM policies? Explain with a real-time example.

**Answer:**

| Feature | IAM Policy | SCP |
|---|---|---|
| Purpose | Grants or denies permissions | Defines maximum available permissions |
| Scope | Users, groups, roles, resources | AWS accounts and OUs |
| Grants permissions | Yes, when applicable | No |
| Explicit Deny | Yes | Yes |
| Management account | Applies | SCP does not restrict it |
| Member accounts | Applies | Applies to member-account principals |

**Example:**

A developer has IAM `AdministratorAccess`, but the Production OU has an SCP denying `ec2:TerminateInstances`.

The developer cannot terminate EC2 instances because the SCP restricts the maximum permissions.

---

## 3. IAM Identity Center (AWS SSO) – Real-Time Scenarios

### Q15. Your organization has 100 engineers managing 30 AWS accounts. How would you provide centralized access without creating IAM users in every account?

**Answer:**

Use AWS IAM Identity Center.

**Implementation:**
1. Enable IAM Identity Center.
2. Configure an identity source such as Microsoft Active Directory or an external identity provider.
3. Create users and groups or synchronize them from the identity source.
4. Create permission sets.
5. Assign permission sets to groups.
6. Assign groups to the required AWS accounts.
7. Users access AWS through the AWS access portal.

**Example:**

| Group | AWS Account | Permission Set |
|---|---|---|
| DevOps Team | Development | PowerUserAccess |
| Developers | Development | DeveloperAccess |
| SRE Team | Production | ReadOnlyAccess |
| Security Team | All Accounts | SecurityAudit |

**Benefits:**
- Centralized authentication.
- Single sign-on.
- Centralized permission management.
- Reduced need for IAM users in individual accounts.

### Q16. A developer can log in through AWS SSO but cannot access the Production account. How would you troubleshoot?

**Answer:**

Check the following:

1. Verify that the user successfully authenticates.
2. Open IAM Identity Center.
3. Check whether the user belongs to the correct group.
4. Verify the group has an assignment to the Production account.
5. Verify the assigned permission set.
6. Check whether the permission set is provisioned successfully.
7. Verify the permission set's IAM policies.
8. Check SCP restrictions on the Production account.
9. Review the AWS access portal and sign-in error details.

**Important:** Successful SSO authentication does not automatically provide access to every AWS account.

### Q17. A developer needs full access to Development but read-only access to Production. How would you configure this?

**Answer:**

Use separate permission sets and account assignments.

**Implementation:**

1. Create a `DeveloperAccess` permission set.
2. Assign it to the developer group in the Development account.
3. Create a `ReadOnlyAccess` permission set.
4. Assign it to the same group in the Production account.
5. Configure session duration and MFA requirements.
6. Validate access by signing in through the AWS access portal.

**Expected result:**
- Development: Developer permissions.
- Production: Read-only permissions.

### Q18. An employee leaves the organization. How would you immediately revoke their access to all AWS accounts?

**Answer:**

Use IAM Identity Center centralized access management.

**Implementation:**
1. Disable the employee's identity in the identity source.
2. Remove or disable the user in IAM Identity Center as appropriate.
3. Remove account assignments and group memberships.
4. Review active console sessions and revoke sessions where supported.
5. Revoke or rotate any separately issued IAM access keys or credentials.
6. Review CloudTrail for recent activity.
7. Verify that the user cannot obtain new AWS account sessions.

**Important:** Disabling SSO prevents new authentication but should not be assumed to instantly terminate every existing AWS session. Address existing sessions and separately issued credentials.

### Q19. Your company wants employees to log in to AWS using corporate Microsoft Active Directory credentials. How would you configure this?

**Answer:**

Integrate IAM Identity Center with the corporate identity provider.

**Implementation:**
1. Enable IAM Identity Center.
2. Select the appropriate identity source.
3. Configure external identity provider integration using SAML 2.0.
4. Configure SCIM provisioning if supported by the identity provider.
5. Map users and groups.
6. Create permission sets.
7. Assign groups to AWS accounts.
8. Test authentication and authorization.

**Benefits:**
- Centralized corporate authentication.
- Reduced password management overhead.
- Centralized user lifecycle management.
- Easier employee onboarding and offboarding.

### Q20. An SRE needs temporary Administrator access to Production for troubleshooting. How would you provide secure access?

**Answer:**

Use IAM Identity Center with a dedicated privileged permission set.

**Implementation:**
1. Create a privileged permission set with Administrator permissions.
2. Restrict assignment to an approved SRE group.
3. Require MFA through the identity provider.
4. Use an approval workflow before granting access.
5. Set a short session duration.
6. Monitor activity through CloudTrail.
7. Remove the assignment after the approved maintenance window.

**Best practice:** Use just-in-time access through an approved access-management workflow rather than permanently assigning AdministratorAccess.

### Q21. Multiple engineers are sharing the same IAM user credentials to access production. What is the recommended solution?

**Answer:**

Replace shared IAM credentials with IAM Identity Center.

**Implementation:**
1. Create individual identities for each engineer.
2. Configure MFA.
3. Create role-based permission sets.
4. Assign users or groups to the appropriate accounts.
5. Remove shared IAM credentials after migration.
6. Audit access through CloudTrail.

**Benefits:**
- Individual accountability.
- Centralized access management.
- Better auditing.
- Easier access revocation.

---

## 4. Combined AWS Organizations + SCP + SSO Scenarios

### Q22. Your organization has 100 AWS accounts. How would you implement centralized access, security, and governance?

**Answer:**

Use AWS Organizations, SCPs, IAM Identity Center, and centralized security services.

**Architecture:**

1. Create AWS Organizations with a management account.
2. Create OUs:
   - Production
   - Non-Production
   - Security
   - Infrastructure
   - Sandbox
3. Move accounts into the respective OUs.
4. Apply SCPs for organization-wide security guardrails.
5. Configure IAM Identity Center for centralized authentication.
6. Create role-based permission sets.
7. Assign groups to AWS accounts.
8. Enable organization-wide CloudTrail.
9. Configure AWS Config and Security Hub for compliance monitoring.
10. Use a dedicated Log Archive account for centralized logging.
11. Use AWS Cost Explorer and Budgets for cost governance.

**Result:** Centralized identity, security, auditing, and cost management.

### Q23. A user has AdministratorAccess through IAM Identity Center but receives AccessDenied while deleting an EC2 instance. How would you investigate?

**Answer:**

Investigate all permission layers.

**Troubleshooting sequence:**

1. Identify the AWS account, role, and user.
2. Check the permission set assigned in IAM Identity Center.
3. Verify the permission set's IAM policies.
4. Check the account's SCPs.
5. Check inherited SCPs from parent OUs and root.
6. Review IAM permission boundaries.
7. Check session policies and resource-based policies where applicable.
8. Review the CloudTrail event for the denied API request.
9. Use IAM Policy Simulator where applicable.

**Most likely cause:** An explicit Deny in an SCP or another applicable policy layer.

### Q24. Your security team wants to ensure that only the Security team can access security-related AWS services across all accounts. How would you implement this?

**Answer:**

Use IAM Identity Center for access assignment and SCPs for organization-level guardrails.

**Implementation:**
1. Create a Security OU or dedicated security accounts.
2. Create a Security Team group in IAM Identity Center.
3. Create a security permission set.
4. Assign it to the required accounts.
5. Restrict other teams using IAM policies and permission sets.
6. Use SCPs to prevent unauthorized modification of protected security configurations.
7. Monitor access through CloudTrail.

**Important:** SCPs are not a substitute for role-based access control. Use IAM Identity Center permission sets to grant the Security team its required access.

### Q25. A new AWS account is created. How would you automatically apply security policies and provide the required team access?

**Answer:**

Use AWS Organizations with automated account provisioning.

**Implementation:**
1. Create the account through AWS Organizations or AWS Control Tower.
2. Place the account in the appropriate OU.
3. Apply inherited SCPs.
4. Configure IAM Identity Center account assignments.
5. Provision centralized CloudTrail and AWS Config.
6. Enable Security Hub and GuardDuty according to the organization's security architecture.
7. Configure account-level budgets and alerts.
8. Validate compliance through AWS Config and security monitoring.

**Automation options:**
- AWS Control Tower Account Factory.
- AWS Organizations APIs.
- AWS CloudFormation StackSets.
- Terraform.

**Result:** New accounts receive consistent governance and security controls.

### Q26. Your organization wants to prevent developers from modifying IAM policies or creating highly privileged IAM users and roles. How would you enforce this?

**Answer:**

Use SCPs to restrict sensitive IAM operations and IAM Identity Center for controlled administrative access.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": [
        "iam:CreateUser",
        "iam:CreateAccessKey",
        "iam:AttachUserPolicy",
        "iam:PutUserPolicy",
        "iam:CreateLoginProfile",
        "iam:CreatePolicyVersion"
      ],
      "Resource": "*"
    }
  ]
}
```

**Implementation:**
1. Identify the IAM operations developers do not require.
2. Create and test the SCP.
3. Attach it to the relevant OU.
4. Grant necessary permissions through IAM Identity Center.
5. Monitor denied and successful IAM operations through CloudTrail.

**Important:** This is an illustrative deny list, not a complete IAM security policy. Protect other role and policy modification paths as required. Ensure legitimate automation and administrative workflows continue to work.

---

## 5. Important Conceptual Follow-up Questions

### Q27. What is the difference between AWS Organizations, SCP, IAM, and IAM Identity Center?

**Answer:**

| Service | Primary Purpose |
|---|---|
| AWS Organizations | Centrally manages multiple AWS accounts |
| SCP | Defines maximum permissions for member-account principals |
| IAM | Manages permissions for AWS users, groups, and roles |
| IAM Identity Center | Centrally manages workforce authentication and account access |

### Q28. Can an SCP grant AdministratorAccess to an AWS user?

**Answer:**

No. SCPs never grant permissions.

They define the maximum permissions available to IAM principals in member accounts. IAM policies must grant the actual permissions.

### Q29. Do SCPs apply to the AWS Organizations Management Account?

**Answer:**

No. SCPs do not restrict the management account.

They apply to member accounts, including their root users, but do not restrict service-linked roles.

### Q30. What happens when an SCP explicitly denies an action but IAM allows it?

**Answer:**

The explicit Deny takes precedence.

The user cannot perform the action, even if an IAM policy grants AdministratorAccess.

### Q31. Can we attach multiple SCPs to an AWS account?

**Answer:**

Yes. Multiple SCPs can be attached to an account or OU.

The effective permissions are determined by the intersection of applicable SCP permissions throughout the organization hierarchy, with explicit Deny taking precedence.

### Q32. What is the difference between AWS SSO and IAM Identity Center?

**Answer:**

AWS Single Sign-On (AWS SSO) was renamed AWS IAM Identity Center.

It provides centralized workforce access to multiple AWS accounts and supported applications using a single identity.

### Q33. Does IAM Identity Center replace IAM?

**Answer:**

No.

IAM Identity Center simplifies workforce authentication and access across accounts. IAM continues to manage permissions inside individual AWS accounts.

### Q34. What is the difference between AWS Organizations and AWS Control Tower?

**Answer:**

| AWS Organizations | AWS Control Tower |
|---|---|
| Manages multiple AWS accounts | Provides a governed multi-account landing zone |
| Supports OUs and SCPs | Uses Organizations and additional governance services |
| Provides consolidated billing | Automates account provisioning and governance |
| Supports centralized policies | Provides preventive and detective controls |

### Q35. What happens if an account is moved from one OU to another?

**Answer:**

The account inherits the SCPs attached to its new OU and its parent hierarchy.

Its effective permissions may change immediately based on the new SCP restrictions.

Before moving production accounts, review the destination OU policies to avoid unexpected access restrictions or workload disruption.

---

## 6. Important AWS Console Navigation – Quick Reference

| Task | AWS Console Navigation |
|---|---|
| Create AWS Organization | AWS Organizations → Settings |
| Create Organizational Unit | AWS Organizations → AWS accounts → Create OU |
| Move an AWS account | AWS Organizations → AWS accounts → Select account → Move |
| Create SCP | AWS Organizations → Policies → Service control policies |
| Attach SCP | AWS Organizations → Policies → Service control policies → Targets |
| Enable IAM Identity Center | IAM Identity Center → Enable |
| Create users/groups | IAM Identity Center → Users / Groups |
| Create permission sets | IAM Identity Center → Multi-account permissions → Permission sets |
| Assign AWS accounts | IAM Identity Center → AWS accounts → Assign users or groups |
| Review API activity | CloudTrail → Event history |
| Review organization compliance | AWS Config → Aggregators |
| Review security findings | Security Hub |
| Analyze AWS spending | Billing and Cost Management → Cost Explorer |

---

## 7. Must-Remember Interview Points

1. AWS Organizations provides centralized multi-account management.
2. SCPs define maximum permissions; they do not grant permissions.
3. SCPs do not restrict the management account or service-linked roles.
4. Explicit Deny always overrides an applicable Allow.
5. SCPs are inherited from the organization root and parent OUs.
6. IAM Identity Center was formerly known as AWS SSO.
7. Permission sets define the permissions assigned to users and groups in AWS accounts.
8. Successful SSO login does not mean the user has access to every AWS account.
9. Disabling a user does not automatically invalidate every already-issued AWS session or independently issued credential.
10. Use CloudTrail to investigate API activity and AccessDenied errors.
11. Use AWS Control Tower for automated multi-account landing-zone governance.
12. Always test SCPs in a non-production OU before organization-wide implementation.

---

**Interview Tip:** For senior AWS Engineer and SRE interviews, explain each scenario in this order:

1. Identify the problem.
2. Explain the AWS service or control used.
3. Describe the implementation steps.
4. Explain how you troubleshoot and validate it.
5. Mention security, operational impact, and rollback considerations.
