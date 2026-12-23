# AWS IAM – Interview Questions and Real-Time Scenario-Based Answers

## Part 1: Basic IAM Interview Questions

### 1. What is AWS IAM and why is it important?

AWS IAM stands for **Identity and Access Management**. It is an AWS service used to securely manage users, groups, roles, and permissions.

IAM helps us:
- Control who can access AWS resources.
- Define what actions users and services can perform.
- Manage authentication and authorization.
- Enforce the principle of least privilege.
- Secure AWS resources from unauthorized access.

### 2. What are IAM users?

- IAM users are identities with unique credentials that can be used to access AWS services.
- IAM users are not separate AWS accounts; they exist within an AWS account.
- IAM users can be created when individual users need access to AWS resources.
- When creating IAM users, we can configure the required access type and permissions.

### 3. What are IAM groups?

- IAM groups are collections of IAM users.
- They simplify permission management by allowing policies to be applied to multiple users.
- When creating an IAM user, we can assign the user to an IAM group with the required permissions.
- Instead of managing permissions individually for many users, we can manage them centrally through groups.

**Example:** We can create separate groups such as Developers, Administrators, and ReadOnlyUsers and assign the required policies to each group.

### 4. What are the different types of IAM policies?

IAM policies are JSON documents that define permissions for accessing AWS resources.

There are three commonly used policy categories:

**1. AWS Managed Policies**
- Created and maintained by AWS.
- Can be attached to IAM users, groups, and roles.
- Example: `AmazonS3ReadOnlyAccess`.

**2. Customer Managed Policies**
- Created and maintained by you or your organization.
- Can be reused across multiple IAM identities.
- Provide greater control over permissions.

**3. Inline Policies**
- Directly embedded into a single IAM user, group, or role.
- Cannot be reused as a standalone policy.
- Useful when permissions are tightly coupled to one specific identity.

### 5. What is an IAM policy?

An IAM policy is a JSON document that defines permissions.

It contains statements that specify:

- **Effect:** Allow or Deny.
- **Action:** AWS service operations.
- **Resource:** AWS resources on which actions are allowed or denied.
- **Condition:** Optional conditions that control when permissions apply.

**Example:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::my-example-bucket/*"
    }
  ]
}
```

This policy allows the attached identity to read objects from the specified S3 bucket.

### 6. Explain IAM roles and their benefits.

IAM roles are identities that provide temporary permissions to trusted entities.

Trusted entities can include:
- AWS services such as EC2 and Lambda.
- Authorized IAM users.
- Applications running on AWS.
- Users or roles from other AWS accounts.

**Benefits of IAM roles:**
- Provide temporary credentials through AWS Security Token Service (STS).
- Eliminate the need to store or share long-term access keys.
- Support cross-account access.
- Help implement least-privilege access.
- Allow AWS services to access other AWS resources securely.

**Example:** An EC2 instance can assume an IAM role to access an S3 bucket without storing AWS access keys on the server.

### 7. What is the difference between an IAM policy and a resource-based policy?

**IAM policy (identity-based policy):**
- Attached to an IAM user, group, or role.
- Defines which AWS actions that identity can perform on specified resources.

**Resource-based policy:**
- Attached directly to an AWS resource.
- Defines who can access the resource and what actions they can perform.
- Example: S3 bucket policy.

| Feature | IAM Policy | Resource-Based Policy |
|---|---|---|
| Policy type | Identity-based | Resource-based |
| Attached to | IAM user, group, or role | AWS resource |
| Controls | What an identity can do | Who can access a resource |
| Example | IAM role policy | S3 bucket policy |

### 8. What is the difference between a trust policy and a permissions policy?

**Trust policy:**
- Defines who or which service is allowed to assume an IAM role.
- It specifies the trusted principal.

**Permissions policy:**
- Defines what actions the assumed role can perform.
- It specifies allowed or denied actions and resources.

**Example:** For an EC2 instance to access S3:
- The role's trust policy allows the EC2 service to assume the role.
- The permissions policy allows the role to read objects from a particular S3 bucket.

### 9. How do you provide temporary access to AWS resources without sharing long-term credentials?

- Use IAM roles and AWS Security Token Service (STS).
- The authorized user or service assumes an IAM role.
- STS generates temporary security credentials.
- These credentials expire after the configured session duration.
- This avoids sharing permanent access keys.

### 10. What is the principle of least privilege in AWS IAM?

The principle of least privilege means providing users and entities only the minimum permissions required to perform their tasks.

It:
- Reduces the risk of unauthorized access.
- Prevents accidental changes to AWS resources.
- Limits the impact of compromised credentials.
- Helps maintain a secure AWS environment.

Permissions should be reviewed regularly, and unnecessary access should be removed.

### 11. How do you secure the AWS account root user?

- Enable strong multi-factor authentication (MFA) for the root user.
- Avoid using the root user for routine administrative activities.
- Create IAM users or use IAM Identity Center for normal access management.
- Do not create or use root access keys.
- Restrict access to root credentials.
- Monitor root user activity through AWS CloudTrail.

### 12. Explain cross-account IAM roles and their use cases.

Cross-account IAM roles allow authorized identities from one AWS account to access resources in another AWS account.

**How it works:**
1. The target AWS account creates an IAM role.
2. The role's trust policy identifies the trusted external account or principal.
3. The role receives the required permissions policy.
4. The authorized identity assumes the role using AWS STS.
5. STS provides temporary credentials.

**Use cases:**
- Centralized administration.
- Access between development and production accounts.
- External vendor or contractor access.
- Shared infrastructure management.

### 13. How can you track changes and monitor IAM activities?

AWS CloudTrail records API activity in an AWS account.

It captures activities such as:
- IAM user creation and deletion.
- IAM policy creation and modification.
- IAM role creation and deletion.
- Permission changes.
- Role assumption activities.

CloudTrail logs can be stored in S3 and monitored using CloudWatch.

CloudTrail helps identify who performed an action, what action was performed, and when it occurred.

### 14. Explain the difference between an IAM user and an IAM role.

| Feature | IAM User | IAM Role |
|---|---|---|
| Identity | Represents a user or application identity | Represents an assumable set of permissions |
| Credentials | Can have long-term credentials | Uses temporary credentials when assumed |
| Password | Can have a console password | Does not have a permanent console password |
| Access keys | Can have long-term access keys | Uses temporary credentials |
| Typical use | Individual identity where needed | AWS workloads and delegated access |

IAM roles are generally preferred for AWS workloads because they avoid storing permanent credentials.

### 15. What is IAM Identity Center?

AWS IAM Identity Center, formerly AWS Single Sign-On, is used to centrally manage user access across multiple AWS accounts and applications.

It supports:
- Centralized user access management.
- Integration with corporate identity providers.
- SAML-based authentication and SCIM provisioning.
- Permission sets.
- Group-based access assignments.
- Centralized access across multiple AWS accounts.

### 16. What are Service Control Policies (SCPs)?

Service Control Policies are used with AWS Organizations to define the maximum available permissions for accounts in an organization.

Important points:
- SCPs can be attached to organizational units (OUs) and accounts.
- They provide centralized permission guardrails.
- They do not grant permissions by themselves.
- IAM permissions must still allow the requested action.
- An applicable explicit deny in an SCP prevents the action.

### 17. What is IAM Access Analyzer?

IAM Access Analyzer helps identify and analyze resource access permissions.

It can help identify:
- Resources shared with external AWS accounts.
- Resources accessible publicly.
- Unintended external access.
- Policy findings that require review.

It helps organizations review permissions and improve access security.

---

## Part 2: IAM Scenario-Based Interview Questions

### 1. Multiple AWS accounts need to grant permissions to users across accounts. How can you achieve this securely?

**Answer:**

"I would use AWS Organizations to centrally manage multiple AWS accounts and cross-account IAM roles to securely grant access between them.

I would configure IAM trust policies and least-privilege permissions in the target accounts. Authorized users can assume these roles using AWS STS, which provides temporary credentials instead of permanent access keys.

Additionally, I would implement:

- Service Control Policies (SCPs) for governance.
- IAM Identity Center for centralized user access.
- CloudTrail for auditing.

This provides secure and scalable multi-account access management."

### 2. A developer needs to access an S3 bucket for a limited time to troubleshoot an issue. How can you provide temporary access without sharing long-term credentials?

**Answer:**

"I would use an IAM role with AWS Security Token Service (STS) to provide temporary access to the S3 bucket.

I would create an IAM role with read-only S3 permissions and allow the developer to assume it using STS AssumeRole.

STS generates temporary credentials that expire after the configured session duration, such as one hour.

This ensures secure access without sharing permanent credentials."

### 3. You want to ensure that all IAM users in your AWS account have MFA enabled. How can you enforce this policy?

**Answer:**

"To ensure all IAM users have MFA enabled, I would create an IAM policy that requires MFA authentication for accessing sensitive AWS resources.

I would use the `aws:MultiFactorAuthPresent` condition key to deny sensitive operations when MFA is not used.

I would apply this policy to all relevant IAM users while allowing the necessary permissions for initial MFA registration.

Additionally, I would use IAM credential reports and AWS Config to identify users without MFA and monitor compliance.

This helps prevent unauthorized access even if a user's password is compromised."

### 4. You are managing a large team of developers and want to reduce the administrative overhead of managing IAM users individually. What solution can you implement?

**Answer:**

"I would implement AWS IAM Identity Center to centrally manage user access across multiple AWS accounts.

I would integrate it with our corporate identity provider, such as Microsoft Entra ID, using SAML and SCIM.

Then I would create permission sets and assign access to developer groups based on their responsibilities.

This eliminates the need to manage individual IAM users in every AWS account, supports centralized authentication and MFA, and simplifies access administration."

### 5. You have a Lambda function that needs to access resources in an S3 bucket. How can you grant this function the necessary permissions securely?

**Answer:**

"I would create an IAM execution role for the Lambda function and attach a least-privilege policy granting access to the required S3 bucket.

I would configure the role's trust policy to allow the Lambda service to assume the role.

Lambda automatically receives temporary credentials, so there is no need to hardcode AWS access keys.

This provides secure and controlled access to S3 resources."

### 6. You need to provide an external contractor with temporary access to your AWS environment. What is a secure way to do this?

**Answer:**

"I would create an IAM role with least-privilege permissions and allow the external contractor to assume it using AWS STS.

STS provides temporary credentials that expire after the configured session duration.

I would configure a restrictive trust policy, enforce MFA where appropriate, and enable CloudTrail auditing.

Once the contractor completes the work, I would remove their access authorization and revoke active sessions if necessary.

This provides secure temporary access without sharing long-term AWS credentials."

### 7. You want to restrict access to certain EC2 instances based on specific tags, such as `Environment=Production`. How can you achieve this?

**Answer:**

"I would implement tag-based access control using AWS IAM policies.

I would tag EC2 instances with attributes such as:

- `Environment=Production`
- `Environment=Development`

Then I would create IAM policies using the `ec2:ResourceTag/Environment` condition key to allow or deny actions based on those tags.

For example, developers could start and stop Development instances but would be restricted from managing Production instances.

I would also protect the tags from unauthorized modification and use least-privilege permissions to enforce security."

### 8. Your organization has multiple departments, each with its own AWS resources. How can you implement IAM policies to isolate access between departments?

**Answer:**

"To isolate AWS resources between departments, I would use AWS Organizations and Service Control Policies.

First, I would create separate AWS accounts for departments such as Finance, HR, Development, and IT.

Next, I would organize these accounts into Organizational Units (OUs).

I would then create SCPs to restrict unauthorized actions and attach them to the appropriate departmental OUs.

For example, I could restrict Finance accounts from performing certain administrative operations and prevent unauthorized cross-account role assumption.

Additionally, I would use IAM Identity Center to assign department-specific access permissions.

This provides centralized governance, stronger account isolation, and consistent security controls across the organization."

### 9. You want to enable developers to launch EC2 instances for development purposes but prevent them from creating overly large instances. How can you enforce instance size restrictions?

**Answer:**

"I would use IAM policies with the `ec2:InstanceType` condition key.

I would configure a policy allowing only approved instance types, such as:

- `t3.micro`
- `t3.small`
- `t3.medium`

I would restrict the creation of larger, unapproved instance types.

For environments with multiple AWS accounts, I would implement AWS Organizations Service Control Policies to enforce these restrictions centrally.

This ensures developers can launch EC2 instances for development while preventing oversized deployments and controlling AWS costs."

### 10. You have an application that needs to access an RDS database securely. How can you ensure the application's credentials are kept secret and rotated regularly?

**Answer:**

"I would use AWS Secrets Manager to securely store RDS credentials and enable automatic password rotation.

I would grant the application's IAM role least-privilege access to retrieve the required secrets securely.

The application would retrieve credentials at runtime instead of hardcoding passwords in configuration files or application code.

This improves credential security and supports regular password rotation."

### 11. An EC2 instance cannot access an S3 bucket even though its IAM role has `s3:GetObject` permission. How would you troubleshoot it?

**Answer:**

"I would troubleshoot the issue systematically:

1. Verify that the EC2 instance is using the expected IAM role through its instance profile.
2. Check the IAM permissions policy for the correct bucket ARN and object ARN.
3. Review the S3 bucket policy for explicit denies or restrictive conditions.
4. Check whether an AWS Organizations SCP, permissions boundary, session policy, or VPC endpoint policy restricts access.
5. Verify that the bucket name and object path are correct.
6. If the object uses SSE-KMS encryption, check whether the IAM role has the required KMS permissions and key policy authorization.
7. Review CloudTrail events for access-denied errors.

An IAM Allow does not override an applicable Explicit Deny.

For cross-account access, both the identity's permissions and the resource owner's authorization must permit the operation."

### 12. An employee has left the organization. How would you immediately remove their AWS access?

**Answer:**

"I would follow the organization's access removal procedure:

1. Disable the user's access through the corporate identity provider or IAM Identity Center.
2. Remove the user's access assignments and group memberships.
3. If an IAM user exists, deactivate console access by removing or disabling the login profile as appropriate.
4. Delete or deactivate the user's access keys.
5. Review and remove any direct policy attachments or other access paths.
6. Review CloudTrail logs for recent activity.
7. Check whether the user had access through cross-account roles or other credentials.

I would also review active sessions and apply the appropriate session-revocation controls where necessary.

This ensures the employee cannot continue accessing AWS resources after leaving the organization."

### 13. A user is receiving an AccessDenied error even though an IAM policy allows the required action. What could be the reason?

**Answer:**

"I would check all the permission layers because an Allow in one IAM policy does not guarantee access.

I would investigate:

1. Explicit Deny in another identity-based or resource-based policy.
2. AWS Organizations SCP restrictions.
3. IAM permissions boundaries.
4. STS session policies.
5. Resource-based policies, such as S3 bucket policies.
6. VPC endpoint policies, where applicable.
7. KMS key policies and KMS permissions if encryption is involved.
8. Incorrect resource ARN or missing permissions for a dependent action.

I would use the IAM policy simulator and CloudTrail to help identify the reason for the access denial."

### 14. A developer accidentally deleted or modified an IAM policy. How would you identify what happened and recover?

**Answer:**

"I would use AWS CloudTrail to identify the API activity.

My troubleshooting steps would be:

1. Search CloudTrail for events such as `DeletePolicy`, `DeletePolicyVersion`, `CreatePolicyVersion`, or `SetDefaultPolicyVersion`.
2. Identify the user or role that performed the operation.
3. Check the event timestamp and affected policy ARN.
4. Review the policy versions if the policy is a customer-managed policy.
5. Restore the required policy version or recreate the policy from an approved backup or infrastructure-as-code definition.
6. Review the permissions of the identity that performed the change.
7. Implement appropriate controls to prevent unauthorized policy modifications.

This helps identify the root cause and restore the required permissions."

### 15. An application is using hardcoded AWS access keys stored on an EC2 instance. How would you improve its security?

**Answer:**

"I would replace the hardcoded access keys with an IAM role attached to the EC2 instance.

My approach would be:

1. Create an IAM role with the minimum required permissions.
2. Configure the trust policy to allow EC2 to assume the role.
3. Attach the role to the EC2 instance through an instance profile.
4. Update the application to use the AWS SDK's default credential provider chain.
5. Remove the hardcoded access keys from application configuration.
6. Deactivate and delete the old access keys after confirming the application works with the role.
7. Review CloudTrail for any suspicious use of the old credentials.

This eliminates the need to store long-term credentials on the EC2 instance."

### 16. Your organization wants to prevent users from creating or modifying IAM policies. How would you enforce this?

**Answer:**

"I would create IAM policies that restrict IAM administration actions for normal users and developer roles.

I would explicitly deny unauthorized actions such as:

- `iam:CreatePolicy`
- `iam:CreatePolicyVersion`
- `iam:SetDefaultPolicyVersion`
- `iam:AttachUserPolicy`
- `iam:AttachRolePolicy`
- `iam:PutUserPolicy`
- `iam:PutRolePolicy`

For multi-account environments, I would also use AWS Organizations SCPs to enforce centralized restrictions.

Only authorized IAM administrators would receive the required permissions.

I would monitor IAM changes through CloudTrail and regularly review access permissions."

### 17. A user has administrator access, but you want to restrict them from accessing a particular AWS service. How can you achieve this?

**Answer:**

"I would use an explicit Deny policy to restrict access to the particular AWS service.

For example, if the user should not access Amazon S3, I could apply an explicit Deny for the required S3 actions.

An explicit Deny overrides an applicable Allow, including permissions granted through an administrator policy.

For organization-wide restrictions, I could also use an SCP.

I would test the policy carefully to ensure that required administrative operations are not unintentionally affected."

### 18. A user can access an S3 bucket from the AWS console but cannot access it through an application or AWS CLI. How would you troubleshoot this?

**Answer:**

"I would check whether the console and application are using the same AWS identity.

My troubleshooting steps would be:

1. Verify the identity used by the AWS CLI or application.
2. Run `aws sts get-caller-identity` to confirm the account and principal.
3. Check whether the CLI or application is using an unexpected profile or access key.
4. Verify the identity's S3 permissions.
5. Check bucket policies and explicit Deny statements.
6. Verify KMS permissions if the bucket objects use SSE-KMS.
7. Review CloudTrail for failed API calls.

The issue may occur because the console session and application are using different credentials or permissions."

### 19. You need to allow an EC2 instance in Account A to access an S3 bucket in Account B. How would you configure cross-account access?

**Answer:**

"I would configure cross-account access using an IAM role and an S3 bucket policy.

My approach would be:

1. In Account A, create or identify an IAM role attached to the EC2 instance.
2. In Account B, create an IAM role that trusts the EC2 instance role from Account A.
3. Attach a least-privilege permissions policy to the target role.
4. Allow the EC2 role to call `sts:AssumeRole` on the target role.
5. Configure the application to assume the target role and use the temporary credentials.
6. If required by the access design, configure the S3 bucket policy to authorize the target role.
7. Review CloudTrail events in both accounts.

This provides controlled cross-account access without sharing permanent credentials."

### 20. You suspect that an IAM access key has been compromised. What steps would you take?

**Answer:**

"I would treat this as a security incident and immediately contain the compromised credentials.

My approach would be:

1. Identify the affected IAM user or credential.
2. Deactivate the compromised access key immediately.
3. Review CloudTrail for suspicious API calls and identify the activities performed.
4. Check whether any unauthorized IAM users, roles, policies, or access keys were created.
5. Investigate any changes to critical AWS resources.
6. Remove unauthorized permissions or resources.
7. Rotate or replace credentials where required.
8. Review the user's permissions and enforce least privilege.
9. Enable or verify MFA and monitoring controls.
10. Document the incident and its remediation.

The priority is to contain the compromise, investigate the impact, and prevent recurrence."

### 21. A role assumption request is failing with an AccessDenied error. How would you troubleshoot it?

**Answer:**

"I would check both the trust relationship and the permissions of the calling identity.

My troubleshooting steps would be:

1. Verify that the target role's trust policy allows the calling principal to assume the role.
2. Check whether the calling identity has `sts:AssumeRole` permission for the target role ARN.
3. Verify the AWS account IDs and role ARN.
4. Check whether MFA or external ID conditions are required by the trust policy.
5. Review any SCP, permissions boundary, or session policy restrictions.
6. Check whether the requested role session duration is within the allowed maximum.
7. Review CloudTrail for the failed `AssumeRole` event.

The trust policy controls who can assume the role, while the caller's permissions must authorize the role-assumption request."

### 22. Your organization wants to identify IAM users who have not used their access keys for a long time. How would you do this?

**Answer:**

"I would use the IAM credential report to review the status and last-used information of IAM credentials.

My approach would be:

1. Generate the IAM credential report.
2. Review access-key status and last-used information.
3. Identify inactive or unused credentials.
4. Confirm with the respective application or resource owners whether the credentials are still required.
5. Deactivate unused access keys.
6. Monitor applications for any impact.
7. Delete credentials that are confirmed to be no longer required.

I would also use IAM Access Analyzer and regular access reviews to identify unnecessary permissions."

### 23. A developer needs permission to restart EC2 instances but should not be able to terminate them. How would you configure IAM?

**Answer:**

"I would create a customer-managed IAM policy that allows only the required EC2 restart operation.

For example, I would allow:

- `ec2:RebootInstances`

I would not grant:

- `ec2:TerminateInstances`
- Other unnecessary EC2 administrative actions.

I would scope the policy to the required EC2 resources and apply conditions such as resource tags if necessary.

This follows the principle of least privilege by allowing the developer to restart instances without giving termination permissions."

### 24. How would you prevent developers from attaching administrator policies to their own IAM users or roles?

**Answer:**

"I would restrict IAM policy-management and attachment operations through IAM policies and, where applicable, AWS Organizations SCPs.

I would restrict actions such as:

- `iam:AttachUserPolicy`
- `iam:AttachRolePolicy`
- `iam:PutUserPolicy`
- `iam:PutRolePolicy`
- `iam:CreatePolicyVersion`
- `iam:SetDefaultPolicyVersion`

I would allow these actions only to authorized IAM administrators.

I would also monitor IAM policy changes through CloudTrail and regularly review permissions to identify privilege escalation risks."

### 25. How would you ensure that an IAM role used by an application can access only one specific S3 bucket?

**Answer:**

"I would create a customer-managed IAM policy with permissions limited to the required bucket.

For example, I would allow:

- `s3:ListBucket` on the specific bucket ARN, if listing is required.
- `s3:GetObject` on the specific object ARN path, if read access is required.
- `s3:PutObject` only if the application needs to upload objects.

I would avoid using wildcard resource permissions such as `arn:aws:s3:::*`.

I would also review the bucket policy and any other applicable permission restrictions to ensure the role cannot access unrelated buckets."

---

## Part 3: Important IAM Troubleshooting Points

### 1. What takes precedence: Allow or Deny?

An applicable explicit Deny always overrides an Allow.

### 2. What happens if an IAM user has no attached permissions?

The user has no permissions by default, unless access is granted through another applicable authorization mechanism, such as a resource-based policy.

### 3. Can an IAM role have access keys?

IAM roles do not have permanent long-term access keys. When a role is assumed, AWS STS provides temporary security credentials.

### 4. Can IAM groups contain other IAM groups?

No. IAM groups can contain IAM users, but cannot contain other IAM groups.

### 5. Can an IAM role be attached to an EC2 instance?

Yes. An IAM role can be attached to an EC2 instance through an instance profile.

### 6. What is the difference between authentication and authorization?

- **Authentication:** Verifies who the user or identity is.
- **Authorization:** Determines what actions that identity is allowed to perform.

### 7. What happens if an IAM policy allows an action but an SCP denies it?

The action is denied. An SCP sets the maximum available permissions for accounts in an organization and does not grant permissions.

### 8. What is the difference between an IAM policy and an SCP?

| Feature | IAM Policy | SCP |
|---|---|---|
| Purpose | Grants or denies permissions to identities | Defines maximum permissions for organization accounts |
| Attached to | IAM users, groups, and roles | AWS Organizations accounts and OUs |
| Grants permissions | Yes, through Allow statements | No |
| Explicit Deny | Overrides applicable Allow | Overrides applicable Allow |

### 9. What is the difference between IAM Access Analyzer and CloudTrail?

- **IAM Access Analyzer:** Helps identify and analyze access permissions, including external or public access.
- **CloudTrail:** Records AWS API activities, including IAM changes and role-assumption events.

### 10. What is the purpose of AWS Secrets Manager in IAM-related security?

AWS Secrets Manager securely stores application secrets, such as database credentials.

It can:
- Store credentials securely.
- Support automatic secret rotation.
- Allow applications to retrieve secrets at runtime.
- Use IAM permissions to control which applications can retrieve secrets.

---

## Part 4: Quick IAM Revision

| Concept | Key Point |
|---|---|
| IAM | Manages identities and permissions in AWS |
| IAM User | Identity with credentials for accessing AWS |
| IAM Group | Collection of IAM users for permission management |
| IAM Role | Assumable identity providing temporary credentials |
| IAM Policy | JSON document defining permissions |
| AWS Managed Policy | Policy created and maintained by AWS |
| Customer Managed Policy | Policy created and maintained by your organization |
| Inline Policy | Policy embedded directly into one IAM identity |
| Trust Policy | Defines who can assume an IAM role |
| Permissions Policy | Defines what actions an identity can perform |
| AWS STS | Provides temporary security credentials |
| IAM Identity Center | Centralized user access management |
| SCP | Organization-level permission guardrail |
| CloudTrail | Records AWS API activity |
| IAM Access Analyzer | Helps identify and analyze access permissions |
| Secrets Manager | Securely stores and rotates secrets |
| Least Privilege | Grant only the permissions required |
| MFA | Additional authentication security |
| Resource-Based Policy | Policy attached directly to an AWS resource |
| Credential Report | Provides information about IAM user credentials |

## Part 5: Important Interview Points to Remember

1. IAM roles are preferred over hardcoded access keys for EC2 and Lambda workloads.
2. A role's trust policy defines who can assume it; its permissions policy defines what it can do.
3. Explicit Deny overrides an applicable Allow.
4. Cross-account access requires appropriate trust and permissions configuration.
5. S3 bucket policies are resource-based policies; IAM policies are identity-based policies.
6. SCPs set permission boundaries for accounts in AWS Organizations; they do not grant permissions by themselves.
7. CloudTrail is used to audit IAM and other AWS API activities.
8. Secrets Manager can securely store and rotate application and database credentials.
9. IAM Identity Center is useful for centralized access management across multiple AWS accounts.
10. IAM credential reports help identify inactive or unused credentials.
11. IAM Access Analyzer helps identify unintended external access.
12. Always follow the principle of least privilege.
13. For AccessDenied errors, check all applicable permission layers, not just the IAM policy.
14. Never store permanent AWS access keys directly in application code or on EC2 instances when an IAM role can be used.
15. Regularly review IAM users, roles, access keys, policies, and permissions.

## Part 6: Useful AWS IAM CLI Commands

### Get the currently used AWS identity

```bash
aws sts get-caller-identity
```

### List IAM users

```bash
aws iam list-users
```

### List IAM groups

```bash
aws iam list-groups
```

### List IAM roles

```bash
aws iam list-roles
```

### List policies attached to a user

```bash
aws iam list-attached-user-policies --user-name USERNAME
```

### List policies attached to a role

```bash
aws iam list-attached-role-policies --role-name ROLE_NAME
```

### Get a role's trust policy

```bash
aws iam get-role --role-name ROLE_NAME
```

### Generate IAM credential report

```bash
aws iam generate-credential-report
```

### Retrieve IAM credential report

```bash
aws iam get-credential-report
```

### Assume an IAM role

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/ExampleRole \
  --role-session-name ExampleSession
```

### Simulate an IAM policy

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:role/ExampleRole \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::example-bucket/*
```

---

## Final Interview Preparation Checklist

Before attending an AWS IAM interview, make sure you can confidently explain:

- [ ] IAM users, groups, and roles.
- [ ] AWS managed, customer managed, and inline policies.
- [ ] Identity-based and resource-based policies.
- [ ] Trust policies and permissions policies.
- [ ] AWS STS and temporary credentials.
- [ ] Cross-account IAM role configuration.
- [ ] IAM Identity Center and permission sets.
- [ ] AWS Organizations and SCPs.
- [ ] MFA enforcement.
- [ ] Root user security.
- [ ] Least-privilege access.
- [ ] IAM policy troubleshooting and AccessDenied errors.
- [ ] IAM credential reports and access-key rotation.
- [ ] CloudTrail auditing.
- [ ] IAM Access Analyzer.
- [ ] IAM roles for EC2 and Lambda.
- [ ] Tag-based access control.
- [ ] Secrets Manager integration.
- [ ] Handling compromised access keys.
- [ ] IAM privilege escalation prevention.

**Interview tip:** For scenario-based questions, explain the solution in this order: identify the access requirement, select the appropriate IAM identity, configure the trust and permissions policies, apply least privilege, validate access, and enable auditing through CloudTrail.
