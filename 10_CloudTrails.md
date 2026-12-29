# AWS CloudTrail

## 1. What is AWS CloudTrail? How does it help with access control and auditing?

**Answer:**

AWS CloudTrail is an auditing and monitoring service that records activity within an AWS account. It helps organizations identify who performed an action, what action was performed, when it happened, and which AWS resource was affected.

CloudTrail captures supported activity through the AWS Management Console, CLI, SDKs and AWS service integrations.

### Key Benefits

1. **API Activity Tracking:** Records supported AWS API calls.
2. **User Accountability:** Identifies the IAM user, assumed role, root user or AWS service associated with an activity.
3. **Security Auditing:** Helps investigate unauthorized access, suspicious activity and accidental resource changes.
4. **Compliance:** Maintains audit records for internal security reviews and regulatory requirements.
5. **Centralized Logging:** Delivers CloudTrail logs to Amazon S3 and can optionally integrate with CloudWatch Logs.
6. **Threat Detection:** CloudTrail activity can be analyzed by Amazon GuardDuty to identify suspicious behavior.
7. **Automated Response:** Amazon EventBridge can detect selected CloudTrail events and trigger automated actions.

### Example Real-Time Scenario

Suppose an EC2 instance in production is unexpectedly terminated.

As an AWS Cloud Engineer, I would:

1. Open **CloudTrail → Event history** in the Region where the EC2 instance was running.
2. Filter by event name: `TerminateInstances`.
3. Identify the IAM user, assumed role or service responsible for the action.
4. Check the event timestamp, instance ID, source IP address and request parameters.
5. Check whether the request was successful or denied.
6. Investigate whether the termination was authorized.
7. Review related events, such as `StopInstances`, `RunInstances` or changes to IAM permissions.
8. Escalate the incident and recover the workload if necessary.

**Expected outcome:** Identify the identity behind the termination request and establish what happened for incident investigation.

---

## 2. What are the different types of CloudTrail events?

CloudTrail supports four event categories.

| Event Type | Purpose | Example |
|---|---|---|
| Management Events | Track control-plane operations on AWS resources | Create EC2, delete VPC, modify Security Group |
| Data Events | Track operations performed on or within resources | S3 GetObject, PutObject, Lambda Invoke |
| Network Activity Events | Record selected network-related API activity, such as VPC endpoint policy enforcement | VPC endpoint network activity |
| Insights Events | Identify unusual patterns in API activity | Sudden increase in API call volume |

### Management Events

These capture control-plane operations, such as creating, modifying or deleting AWS resources.

Examples:
- `RunInstances`
- `TerminateInstances`
- `CreateSecurityGroup`
- `AuthorizeSecurityGroupIngress`
- `DeleteBucket`
- `AttachRolePolicy`

Management events can be configured as:
- Read events – actions that retrieve information.
- Write events – actions that modify resources.

### Data Events

These capture data-plane operations performed on supported resources.

Examples:
- S3 `GetObject`
- S3 `PutObject`
- S3 `DeleteObject`
- Lambda `Invoke`
- DynamoDB item-level operations

**Important:** Data events are not enabled by default for trails and event data stores. They can generate significant event volumes and additional charges.

### Insights Events

CloudTrail Insights helps identify unusual API activity, such as unexpected increases in write API calls or API error rates.

It is useful for detecting abnormal operational patterns.

---

## 3. What is CloudTrail Event History? How long are events retained?

**Answer:**

CloudTrail Event History provides a searchable and downloadable record of the previous **90 days of management events in each AWS Region**.

It is automatically available for AWS accounts.

### Important Points

- Event History is available without creating a trail.
- It records management events, not data events.
- Events are displayed region-wise.
- It supports searching by event name, username, resource and other available attributes.
- Events can be downloaded in JSON or CSV format.
- It does not provide long-term archival storage.

For long-term retention, configure a CloudTrail trail to deliver logs to S3 or use CloudTrail Lake.

### Real-Time Scenario

**Question:** An application team reports that a Security Group rule was deleted 6 months ago. How would you investigate?

**Answer:**

1. Event History cannot provide the complete six-month history because it only retains the previous 90 days.
2. Check the centralized CloudTrail S3 bucket.
3. Search for the `RevokeSecurityGroupIngress` or `RevokeSecurityGroupEgress` event.
4. Identify the IAM identity, timestamp, source IP and affected Security Group.
5. Review the related activity and provide the audit evidence.

---

## 4. What is a CloudTrail Trail? How do you configure centralized logging?

**Answer:**

A CloudTrail Trail is a configuration that enables ongoing delivery of selected AWS account activity to Amazon S3.

It can optionally deliver events to CloudWatch Logs for monitoring and alerting.

### Configuration Procedure

1. Open **AWS Console → CloudTrail → Trails**.
2. Select **Create trail**.
3. Enter a trail name, for example `Organization-Audit-Trail`.
4. Enable a multi-Region trail.
5. Enable management events (read and write events as required).
6. Configure data events for important resources such as S3 buckets or Lambda functions.
7. Select or create a centralized S3 bucket.
8. Enable log file SSE-KMS encryption if required.
9. Enable log file integrity validation.
10. Configure CloudWatch Logs integration if real-time monitoring is required.
11. Create the trail and verify that logs are delivered to S3.

### Recommended Enterprise Architecture

```text
          AWS Organization
                 |
        Multiple AWS Accounts
                 |
       Multi-Region CloudTrail
                 |
        Centralized S3 Bucket
                 |
        +--------+--------+
        |                 |
    CloudWatch Logs    Long-term
        |              Retention
     Metric Filters
        |
    CloudWatch Alarms
        |
       SNS
        |
   Security Team
```

### Important Interview Points

- A multi-Region trail captures supported events across enabled Regions.
- An organization trail can collect events across AWS Organization accounts.
- S3 provides centralized long-term log storage.
- CloudWatch Logs supports monitoring and alerting.
- S3 lifecycle policies can move older logs to lower-cost storage classes.
- S3 versioning, restricted bucket policies and appropriate retention controls help protect audit records.

---

## 5. CloudTrail vs CloudWatch vs AWS Config

| Feature | CloudTrail | CloudWatch | AWS Config |
|---|---|---|---|
| Primary Purpose | API activity auditing | Operational monitoring | Resource configuration tracking |
| Main Question | Who changed what and when? | Is the system healthy? | What is the resource configuration and how did it change? |
| Tracks | API and account activity | Metrics, logs and alarms | Resource configurations and compliance |
| Example | Who terminated EC2? | Why is EC2 CPU high? | Which Security Group has unrestricted SSH access? |
| Alerting | Through EventBridge or CloudWatch integrations | CloudWatch Alarms | Config Rules and integrations |

**Interview Tip:**

- CloudTrail tells you who performed an action.
- CloudWatch tells you how the system is performing.
- AWS Config tells you how resource configurations changed and whether they comply with defined rules.

---

## 6. Real-Time Scenario-Based Interview Questions

### Q1. A production EC2 instance was terminated accidentally. How do you identify who terminated it?

**Answer:**

I would use CloudTrail to investigate the termination event.

Steps:

1. Open CloudTrail Event History in the affected Region.
2. Search for `TerminateInstances`.
3. Filter using the affected instance ID and approximate event time.
4. Inspect the event JSON.
5. Check the following fields:

| Field | Purpose |
|---|---|
| `eventName` | API action performed |
| `eventTime` | Time of the API request |
| `userIdentity` | Identity responsible for the request |
| `sourceIPAddress` | Source IP address, when available |
| `userAgent` | Client used to make the request |
| `requestParameters` | Request details, including instance ID |
| `errorCode` | Indicates whether the request failed |
| `responseElements` | Response details, when available |

6. Determine whether the request came from a human user, assumed role, automation or AWS service.
7. Escalate and recover the instance from an AMI or backup if necessary.

**Interview takeaway:** CloudTrail provides the audit trail required to identify the identity and API request responsible for the termination.

### Q2. Someone deleted an important S3 object. How would you investigate?

**Answer:**

I would check whether S3 object-level data events were enabled in CloudTrail for the affected bucket.

Steps:

1. Open CloudTrail Event History and check whether relevant events are available through an appropriate trail or event data store.
2. Search the S3 data events for `DeleteObject`.
3. Identify the bucket and object key.
4. Inspect `userIdentity`, `eventTime`, `sourceIPAddress` and request details.
5. Determine whether the request came from an IAM user, role or application.
6. If S3 Versioning was enabled, check whether the previous object version can be restored.
7. If the activity is suspicious, review IAM permissions and restrict the responsible access path.

**Important:** S3 object-level operations are data events. They are not shown in CloudTrail Event History and must be explicitly configured for ongoing collection.

### Q3. An IAM user attached AdministratorAccess to another IAM user. How do you investigate?

**Answer:**

I would use CloudTrail to identify the IAM policy modification.

Steps:

1. Open CloudTrail Event History.
2. Search for `AttachUserPolicy`.
3. Identify the IAM user or role responsible.
4. Check the target IAM username and attached policy ARN.
5. Review the event timestamp, source IP and user identity.
6. Search for related events such as `CreatePolicyVersion`, `PutUserPolicy`, `AttachRolePolicy` and `CreateAccessKey`.
7. Confirm whether the change was approved.
8. If unauthorized, revoke the excessive permission, rotate compromised credentials where necessary and investigate the root cause.

**Interview takeaway:** CloudTrail helps investigate privilege escalation and unauthorized IAM policy changes.

### Q4. An EC2 Security Group was modified, exposing SSH (port 22) to the internet. How do you investigate?

**Answer:**

I would search CloudTrail for Security Group modification events.

Relevant API events:

- `AuthorizeSecurityGroupIngress`
- `ModifySecurityGroupRules`
- `RevokeSecurityGroupIngress`

Steps:

1. Open CloudTrail Event History in the affected Region.
2. Search for the relevant event name.
3. Identify the Security Group ID.
4. Inspect the request parameters to identify the port and CIDR range.
5. Identify the IAM user or assumed role responsible.
6. Check the source IP address and timestamp.
7. Revert the unauthorized rule.
8. Review IAM permissions and establish preventive controls.

**Interview takeaway:** CloudTrail identifies the API request responsible for a Security Group configuration change.

### Q5. Someone disabled CloudTrail logging. How would you investigate and prevent this?

**Answer:**

I would investigate the CloudTrail configuration changes and protect the audit trail against unauthorized modifications.

Relevant API events:

- `StopLogging`
- `DeleteTrail`
- `UpdateTrail`
- `PutEventSelectors`
- `PutInsightSelectors`

Steps:

1. Check the existing trail status and logging configuration.
2. Search CloudTrail for the above events.
3. Identify the IAM identity responsible.
4. Check whether the trail was stopped, deleted or its event selectors modified.
5. Restore the required logging configuration if authorized.
6. Restrict CloudTrail modification permissions using IAM policies and SCPs.
7. Use an organization trail where appropriate.
8. Store logs in a separate centralized logging account with restrictive S3 bucket policies.
9. Create EventBridge rules to alert on sensitive CloudTrail changes.

**Important:** CloudTrail cannot guarantee detection of every logging disruption using the same trail that has been disabled. Use organization-level governance and independent monitoring controls.

### Q6. A developer says they did not terminate an EC2 instance, but CloudTrail shows an assumed role. How do you identify the actual person?

**Answer:**

An assumed role event may represent temporary credentials obtained through AWS STS.

I would inspect the `userIdentity` section.

Important fields:

- `type`
- `arn`
- `principalId`
- `sessionContext`
- `sessionIssuer`
- `sourceIdentity`, if configured and available

Steps:

1. Identify the assumed role ARN.
2. Check the role session name.
3. Examine the associated STS `AssumeRole` event.
4. Correlate the session with the original identity, such as an IAM Identity Center user or federated identity.
5. Check source identity and session tags where available.
6. Correlate the timestamp with the identity provider or access-management audit logs.

**Interview takeaway:** Assumed-role events use temporary credentials. The role ARN alone may not identify the human user, so correlate the role session with its originating identity.

### Q7. How do you identify failed API calls or unauthorized access attempts?

**Answer:**

I would use CloudTrail to investigate failed API requests and authorization errors.

Steps:

1. Open CloudTrail Event History.
2. Search for the relevant service and event name.
3. Inspect `errorCode` and `errorMessage`.
4. Check `userIdentity`, `sourceIPAddress` and `userAgent`.
5. Identify whether the failure was caused by missing IAM permissions, an explicit deny, an SCP, a resource policy or another authorization control.
6. Correct the permission issue only after confirming the required access.

Examples of errors:

- `AccessDenied`
- `UnauthorizedOperation`
- `AccessDeniedException`

**Interview takeaway:** CloudTrail helps identify the failed API request and provides evidence for troubleshooting access-denied errors.

### Q8. Your organization has 20 AWS accounts and five Regions. How would you centralize CloudTrail logs?

**Answer:**

I would use AWS Organizations and an organization trail.

Steps:

1. Configure AWS Organizations with the required accounts.
2. Create a centralized logging account.
3. Create an organization trail from the management or delegated administrator account, as appropriate.
4. Enable multi-Region logging.
5. Configure a centralized S3 bucket in the logging account.
6. Configure the bucket policy to allow CloudTrail delivery.
7. Enable management events and select required data events.
8. Enable log file integrity validation.
9. Restrict access to the centralized logging bucket.
10. Configure CloudWatch Logs and EventBridge for monitoring and alerts.

**Interview takeaway:** Organization trails simplify centralized audit collection across multiple accounts and Regions.

### Q9. The security team wants immediate alerts whenever someone deletes an EC2 instance. How would you implement this?

**Answer:**

I would integrate CloudTrail with Amazon EventBridge and Amazon SNS.

Architecture:

```text
EC2 TerminateInstances API
          |
       CloudTrail
          |
      EventBridge
          |
     Matching Rule
          |
         SNS
          |
    Security Team
```

Implementation:

1. Ensure CloudTrail management events are being recorded.
2. Open Amazon EventBridge.
3. Create a rule using the CloudTrail event pattern.
4. Match the event source `ec2.amazonaws.com`.
5. Match the event name `TerminateInstances`.
6. Configure SNS as the target.
7. Subscribe the security team to the SNS topic.
8. Test the rule using an approved test instance.

Example EventBridge event pattern:

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventSource": ["ec2.amazonaws.com"],
    "eventName": ["TerminateInstances"]
  }
}
```

**Important:** This rule detects the API request, not necessarily a confirmed successful termination. For success-only alerting, also filter out events containing `errorCode` or validate the resulting instance state.

### Q10. An auditor asks for proof that CloudTrail log files have not been modified. What will you do?

**Answer:**

I would enable CloudTrail log file integrity validation.

Steps:

1. Open CloudTrail → Trails.
2. Select the required trail.
3. Enable log file integrity validation.
4. CloudTrail generates digest files containing information used to validate delivered log files.
5. Use the CloudTrail digest validation capability to verify the log file integrity.
6. Preserve the S3 logs and digest files according to the organization's retention policy.

**Interview takeaway:** Log file integrity validation helps detect whether delivered CloudTrail log files have been modified or deleted after delivery. It does not prevent deletion or modification.

### Q11. The organization wants to know whether someone accessed sensitive S3 objects. Is enabling management events sufficient?

**Answer:**

No. S3 object access is generally recorded as a data event, not a management event.

Steps:

1. Open CloudTrail → Trails.
2. Edit the required trail.
3. Configure data events for the relevant S3 bucket or objects.
4. Use advanced event selectors to restrict logging to required buckets and operations.
5. Include relevant events such as `GetObject`, `PutObject` and `DeleteObject`.
6. Save the configuration.
7. Test by accessing a test object.
8. Verify that the event is delivered to the configured destination.

**Important:** Data events can generate high volumes and additional charges. Avoid enabling them indiscriminately across every bucket if only specific sensitive resources need auditing.

### Q12. An EC2 instance is creating unexpected AWS resources through an application role. How do you investigate?

**Answer:**

I would investigate the API activity associated with the EC2 instance's IAM role.

Steps:

1. Identify the IAM instance profile and attached IAM role.
2. Search CloudTrail for unexpected resource creation events such as `RunInstances`, `CreateVolume`, `CreateSnapshot` or `CreateSecurityGroup`.
3. Inspect `userIdentity` and identify the assumed-role session.
4. Check the source IP, user agent, request parameters and event time.
5. Correlate the activity with the EC2 instance and application logs.
6. Review the role's IAM policies and trust relationship.
7. If compromise is suspected, contain the instance, restrict the role's permissions and investigate credential misuse.

**Interview takeaway:** CloudTrail helps trace AWS API activity back to the IAM role used by an EC2 workload.

### Q13. You need to investigate an AWS account compromise that occurred 120 days ago. How will you proceed?

**Answer:**

CloudTrail Event History is insufficient because it only retains the previous 90 days of management events.

I would:

1. Identify the centralized CloudTrail S3 bucket.
2. Search archived logs for the affected account, Region and time range.
3. Identify suspicious events such as `ConsoleLogin`, `AssumeRole`, `CreateAccessKey`, `AttachUserPolicy` and resource modification events.
4. Correlate event IDs, identities, timestamps and source IP addresses.
5. Review GuardDuty findings and other available security logs.
6. Document the timeline and affected resources.

If CloudTrail logs were not retained for that period, the missing history may not be recoverable.

**Interview takeaway:** Configure long-term CloudTrail retention before incidents occur.

### Q14. How do you detect an unusual increase in API activity?

**Answer:**

I would use CloudTrail Insights to identify unusual API activity patterns.

Steps:

1. Open CloudTrail → Trails or CloudTrail Lake event data stores.
2. Enable CloudTrail Insights for supported event types.
3. Configure the required event collection.
4. Review generated Insights events.
5. Investigate the IAM identity, API name, Region and time period.
6. Correlate with application deployments, automation jobs and security findings.

**Interview takeaway:** CloudTrail Insights helps detect unusual API activity, such as unexpected increases in write API calls or API error rates. Additional charges apply.

---

## 7. Important CloudTrail API Events for AWS IaaS Administrators

| AWS Service | Event Name | Purpose |
|---|---|---|
| EC2 | `RunInstances` | EC2 instance launched |
| EC2 | `TerminateInstances` | EC2 instance terminated |
| EC2 | `StopInstances` | EC2 instance stopped |
| EC2 | `StartInstances` | EC2 instance started |
| EC2 | `AuthorizeSecurityGroupIngress` | Inbound Security Group rule added |
| EC2 | `RevokeSecurityGroupIngress` | Inbound Security Group rule removed |
| EC2 | `CreateVolume` | EBS volume created |
| EC2 | `DeleteVolume` | EBS volume deleted |
| EC2 | `CreateSnapshot` | EBS snapshot created |
| EC2 | `ModifyInstanceAttribute` | EC2 instance attribute modified |
| IAM | `CreateUser` | IAM user created |
| IAM | `CreateAccessKey` | Access key created |
| IAM | `AttachUserPolicy` | Policy attached to IAM user |
| IAM | `AttachRolePolicy` | Policy attached to IAM role |
| IAM | `PutUserPolicy` | Inline user policy created or updated |
| IAM | `CreatePolicyVersion` | IAM managed policy version created |
| S3 | `CreateBucket` | S3 bucket created |
| S3 | `DeleteBucket` | S3 bucket deleted |
| S3 | `PutBucketPolicy` | Bucket policy modified |
| RDS | `CreateDBInstance` | RDS instance created |
| RDS | `DeleteDBInstance` | RDS instance deleted |
| RDS | `ModifyDBInstance` | RDS instance modified |
| CloudTrail | `StopLogging` | Trail logging stopped |
| CloudTrail | `DeleteTrail` | Trail deleted |
| CloudTrail | `UpdateTrail` | Trail configuration modified |
| CloudTrail | `PutEventSelectors` | Event selectors modified |

**Note:** S3 bucket-level operations such as `CreateBucket` and `PutBucketPolicy` are management events. S3 object-level operations such as `GetObject` and `DeleteObject` are data events.

---

## 8. Useful AWS CLI Commands for CloudTrail Investigation

### 1. List configured trails

```bash
aws cloudtrail describe-trails \
  --region us-east-1
```

### 2. Check whether a trail is logging

```bash
aws cloudtrail get-trail-status \
  --name Organization-Audit-Trail \
  --region us-east-1
```

### 3. Search EC2 termination events

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=TerminateInstances \
  --region us-east-1
```

### 4. Search events by IAM username

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=Username,AttributeValue=admin-user \
  --region us-east-1
```

### 5. Search Security Group changes

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=AuthorizeSecurityGroupIngress \
  --region us-east-1
```

### 6. Check recent CloudTrail log delivery status

```bash
aws cloudtrail get-trail-status \
  --name Organization-Audit-Trail \
  --region us-east-1
```

Check fields such as:

- `IsLogging`
- `LatestDeliveryTime`
- `LatestDeliveryError`
- `LatestDigestDeliveryTime`

**Note:** `lookup-events` searches management event history and is subject to its lookup limitations. For S3 data events and long-term investigation, query the configured trail logs or CloudTrail Lake event data store.

---

## 9. CloudTrail Security Best Practices

1. Enable a multi-Region trail to capture activity across AWS Regions.
2. Use AWS Organizations organization trails for centralized multi-account auditing.
3. Store logs in a dedicated centralized logging account.
4. Enable log file integrity validation.
5. Encrypt logs using SSE-KMS where required.
6. Restrict S3 bucket access using least-privilege bucket policies.
7. Enable S3 versioning and appropriate retention controls.
8. Configure S3 lifecycle policies for long-term archival.
9. Enable required S3 and Lambda data events for sensitive resources.
10. Use EventBridge to alert on sensitive API activity.
11. Monitor CloudTrail configuration changes.
12. Restrict permissions to stop, delete or modify trails.
13. Use SCPs to prevent member accounts from disabling centrally managed logging where appropriate.
14. Periodically verify trail health and log delivery.
15. Avoid logging unnecessary high-volume data events to control costs.

---

## 10. Important Interview Questions – Quick Revision

| Question | Short Answer |
|---|---|
| Is CloudTrail enabled by default? | Event History is available by default and records management events. |
| How long does Event History retain events? | 90 days per Region. |
| Does Event History show S3 GetObject events? | No. S3 object-level data events require separate configuration. |
| Where are CloudTrail logs stored? | Amazon S3 for trail delivery; optionally CloudWatch Logs or CloudTrail Lake. |
| Can CloudTrail prevent unauthorized API calls? | No. IAM, SCPs and resource policies enforce permissions. |
| Can CloudTrail monitor multiple Regions? | Yes, using a multi-Region trail. |
| Can CloudTrail monitor multiple AWS accounts? | Yes, using AWS Organizations organization trails. |
| How do you alert on EC2 termination? | CloudTrail + EventBridge + SNS. |
| How do you detect unusual API activity? | CloudTrail Insights. |
| How do you protect log integrity? | Enable log file integrity validation and protect the S3 destination. |
| Does CloudTrail replace CloudWatch? | No. They serve different monitoring and auditing purposes. |
| Does CloudTrail record console logins? | Yes, supported console sign-in activity is recorded as management events. |
| Can CloudTrail identify the human behind an assumed role? | Often, by correlating role-session details with the originating identity and authentication logs. |

---

## 11. One-Line Interview Answer

I would use AWS CloudTrail to record and audit AWS API activity across accounts and Regions, identify the IAM identities behind resource changes, investigate security incidents, and support compliance requirements. For enterprise environments, I would centralize logs in a protected S3 bucket, enable required data events, and integrate CloudTrail with EventBridge, CloudWatch and GuardDuty for monitoring and security response.
