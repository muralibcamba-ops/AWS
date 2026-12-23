# AWS Cloud IaaS -- Systems Engineer / Cloud Administrator Interview Preparation

> **Purpose:** A practical revision guide for experienced AWS
> infrastructure, cloud operations, systems engineering, and cloud
> administrator candidates. Use the answers as speaking points, then
> support them with examples from your own production experience.
>
> **How to use this guide:** For scenario questions, explain (1)
> requirements and assumptions, (2) architecture or troubleshooting
> approach, (3) security and availability, (4) monitoring and
> validation, and (5) cost or operational trade-offs. Avoid simply
> listing AWS services.

------------------------------------------------------------------------

## 1. AWS Architecture and Well-Architected Framework

### Q1. You have a web application that needs to handle fluctuating traffic. How would you design the architecture to handle peak traffic?

**Answer:**

I would design a highly available, scalable, and cost-efficient
architecture using an Application Load Balancer (ALB), EC2 Auto Scaling,
and a Multi-AZ deployment. This allows the application to add capacity
during traffic spikes and remove excess capacity when demand decreases.

A typical architecture:

``` text
Users
  |
Route 53
  |
CloudFront + AWS WAF
  |
Application Load Balancer (ALB)
  |
  +----------------------+----------------------+
  |                      |                      |
AZ-A                   AZ-B                   (additional AZs)
EC2 Auto Scaling       EC2 Auto Scaling
  |                      |
  +---------- Application tier ---------------+
                         |
             ElastiCache / RDS or Aurora
                         |
                  S3 / SQS as needed
```

Key design decisions:

1.  **Traffic distribution:** Use an ALB to distribute HTTP/HTTPS
    traffic across healthy targets in multiple Availability Zones.
2.  **Elastic compute:** Use an EC2 Auto Scaling Group (ASG) with
    minimum, desired, and maximum capacity.
3.  **Scaling signals:** Use CloudWatch metrics and target-tracking or
    step-scaling policies. A target such as 50--60% average CPU may be a
    starting point, but it must be validated through load testing and
    workload metrics.
4.  **Caching:** Use CloudFront for static and cacheable content, and
    ElastiCache for frequently accessed application data.
5.  **Database protection:** Use RDS/Aurora with an appropriate Multi-AZ
    design. Add read replicas for read-heavy workloads where supported
    and appropriate.
6.  **Asynchronous processing:** Use SQS to buffer background jobs and
    absorb bursts.
7.  **Security:** Use WAF, TLS, IAM roles, private subnets, security
    groups, and encryption.
8.  **Operations:** Monitor latency, request count, 4xx/5xx errors,
    target health, CPU, memory (through an agent where needed), and
    database metrics.

**Follow-up: What if traffic increases suddenly before Auto Scaling
launches instances?**

Maintain sufficient baseline capacity, configure scaling policies using
metrics that react early, and consider warm pools or pre-baked AMIs to
reduce launch time. For predictable peaks, use scheduled or predictive
scaling. Scaling is not instantaneous, so load testing and capacity
planning are important.

**Follow-up: What if the database becomes the bottleneck?**

Identify slow queries and lock contention, review indexes and connection
usage, introduce caching, use read replicas for read-heavy workloads,
and consider connection pooling. Check database CPU, memory, IOPS,
storage throughput, and connection limits before resizing.

**Follow-up: How do you reduce cost after the peak?**

Use scale-in policies and suitable minimum/maximum capacity, right-size
instances, and use Savings Plans or Reserved Instances for predictable
baseline usage. Keep burst capacity flexible and review actual
utilization before committing.

**30-second answer:**

"I would deploy the application across multiple Availability Zones
behind an ALB and use an EC2 Auto Scaling Group to handle fluctuating
traffic. CloudWatch would monitor application and infrastructure metrics
and drive scaling policies. I would use CloudFront and ElastiCache to
reduce backend load, SQS to buffer asynchronous work, and an appropriate
Multi-AZ RDS or Aurora design for database availability. I would
validate the scaling thresholds through load testing and optimize cost
through right-sizing and scale-in policies."

### Q2. What would you consider when designing an AWS cloud solution?

**Answer:**

I start by understanding business requirements, workload
characteristics, availability targets, security and compliance
requirements, budget, and recovery objectives. I then design around:

-   **Security:** IAM least privilege, roles, MFA, network segmentation,
    encryption at rest and in transit, Secrets Manager or Systems
    Manager Parameter Store.
-   **Reliability:** Multi-AZ deployment, health checks, backups, fault
    isolation, tested recovery procedures, and removal of single points
    of failure.
-   **Performance efficiency:** Appropriate instance families, storage
    types, caching, database optimization, and load testing.
-   **Cost optimization:** Right-sizing, Auto Scaling, S3 lifecycle
    policies, budgets, cost allocation tags, and review of idle
    resources.
-   **Operational excellence:** Infrastructure as Code, monitoring,
    logging, patching, change management, runbooks, and incident
    reviews.
-   **Disaster recovery:** Defined RTO and RPO, backup validation, and a
    recovery strategy appropriate to business impact.

### Q3. Explain the AWS Well-Architected Framework.

The six pillars are:

  -----------------------------------------------------------------------
  Pillar                  Main focus              Example practices
  ----------------------- ----------------------- -----------------------
  Operational excellence  Operate and improve     Runbooks, automation,
                          workloads               observability, incident
                                                  reviews

  Security                Protect systems and     Least privilege,
                          data                    encryption, detection,
                                                  secure network design

  Reliability             Recover from failures   Multi-AZ, backups,
                                                  fault isolation, tested
                                                  recovery

  Performance efficiency  Use resources           Right instance types,
                          efficiently             caching, load testing

  Cost optimization       Avoid unnecessary spend Rightsizing, budgets,
                                                  lifecycle policies,
                                                  Savings Plans

  Sustainability          Reduce resource         Efficient utilization,
                          consumption             managed services,
                                                  right-sized resources
  -----------------------------------------------------------------------

### Q4. What do you think AWS is missing from a Solutions Architect's perspective?

**Answer:**

AWS is a mature platform, but large organizations can still face
complexity in cost predictability, multi-account governance, IAM policy
management, and end-to-end observability. From an operations
perspective, better unified visibility and simpler governance workflows
can reduce operational overhead. I would frame this as areas where
implementation and tooling can improve, rather than saying AWS lacks
core capabilities.

### Q5. Design a YouTube-like video streaming platform on AWS.

**Answer:**

I would design a globally distributed architecture focused on
high-throughput uploads, asynchronous video processing, durable object
storage, and low-latency delivery.

-   Route 53 for DNS and CloudFront for global content delivery.
-   AWS WAF and Shield for web and DDoS protection.
-   ALB in front of a horizontally scalable application tier on ECS,
    EKS, or EC2 Auto Scaling.
-   S3 for original uploads and transcoded video assets.
-   SQS or EventBridge to decouple upload events from processing.
-   AWS Elemental MediaConvert for transcoding into multiple formats and
    bitrates.
-   DynamoDB or Aurora/RDS for metadata and application transactions,
    selected according to access patterns.
-   ElastiCache for frequently accessed metadata or session data where
    appropriate.
-   CloudWatch, CloudTrail, IAM, KMS, backups, and cross-Region recovery
    according to business requirements.

I would also address upload authorization, content moderation workflows,
data lifecycle, cache invalidation, origin protection, capacity
planning, and cost per delivered GB.

### Q6. Design an e-commerce application on AWS.

**Answer:**

-   Route 53, CloudFront, and WAF for DNS, content delivery, and web
    protection.
-   ALB and ECS with Fargate, EKS, or EC2 Auto Scaling for the
    application tier across multiple AZs.
-   Aurora/RDS for transactional customer and order data.
-   DynamoDB for suitable high-scale key-value access patterns such as
    cart or session workloads.
-   S3 for product images and static content.
-   ElastiCache for frequently accessed data.
-   SQS and EventBridge for decoupled order, invoice, notification, and
    fulfillment workflows.
-   A compliant external payment gateway for payment processing; do not
    store sensitive payment data unless the organization is designed and
    certified to do so.
-   IAM, private subnets, security groups, KMS, Secrets Manager,
    CloudWatch, CloudTrail, backups, and tested recovery procedures.

I would validate the design with load, security, failover, and recovery
tests.

### Q7. An application currently runs on one EC2 instance. How would you make it highly available and fault tolerant?

**Answer:**

I would first identify whether the application is stateless and whether
its data is stored locally. Then I would:

1.  Create a repeatable machine image or launch template.
2.  Deploy instances in an Auto Scaling Group across at least two AZs.
3.  Place an ALB in front of the instances and configure meaningful
    health checks.
4.  Move shared uploads and persistent files to durable shared/object
    storage such as S3 or an appropriate managed file service.
5.  Use RDS Multi-AZ or another suitable highly available data design.
6.  Configure CloudWatch alarms, logs, and notifications.
7.  Test instance termination, AZ impairment, database failover, and
    restoration.

A load balancer alone does not make the application highly available if
the database, storage, or application state remains a single point of
failure.

------------------------------------------------------------------------

## 2. Core AWS IaaS Services

### Q8. What is the difference between an AWS Region, Availability Zone, and edge location?

-   **Region:** A separate geographic area containing multiple AZs.
-   **Availability Zone:** One or more discrete data centers with
    independent power, networking, and connectivity within a Region. AZs
    are designed to be isolated from failures in other AZs.
-   **Edge location:** A point of presence used by services such as
    CloudFront to deliver content closer to users.

Choose a Region based on latency, data residency, service availability,
compliance, and cost. Use multiple AZs for in-Region high availability.

### Q9. Explain EC2 instance types and how you select one.

EC2 families are optimized for different workloads:

-   **General purpose:** Balanced CPU, memory, and networking.
-   **Compute optimized:** CPU-intensive workloads.
-   **Memory optimized:** In-memory databases, analytics, and
    memory-heavy applications.
-   **Storage optimized:** High local storage I/O workloads.
-   **Accelerated computing:** GPU or specialized accelerator workloads.

I review CPU, memory, network throughput, storage IOPS/throughput,
licensing, architecture compatibility, and workload benchmarks. I
right-size based on measured utilization rather than selecting a larger
instance by default.

### Q10. What is the difference between stopping, rebooting, and terminating an EC2 instance?

-   **Reboot:** Restarts the operating system on the same instance;
    instance identity and most attached resources remain.
-   **Stop:** Shuts down an EBS-backed instance. It can later be started
    again; instance-store data is lost, and public IPv4 behavior may
    change unless an Elastic IP is used.
-   **Terminate:** Deletes the instance. EBS volumes are deleted or
    retained according to their delete-on-termination settings;
    instance-store data is lost.

For production, confirm backups, volume retention, and application
impact before stopping or terminating.

### Q11. What is the difference between EBS, EFS, and S3?

  -----------------------------------------------------------------------
  Service                 Type                    Typical use
  ----------------------- ----------------------- -----------------------
  EBS                     Block storage           Persistent disks
                                                  attached to EC2

  EFS                     Managed NFS file        Shared Linux file
                          storage                 system accessed by
                                                  multiple instances

  S3                      Object storage          Backups, logs, static
                                                  assets, data lakes,
                                                  application objects
  -----------------------------------------------------------------------

EBS is generally attached to an instance in an AZ; EFS provides shared
file access; S3 is accessed through APIs and is not a mounted block
device by default.

### Q12. Explain EBS volume types and snapshots.

EBS offers SSD-backed and HDD-backed volume families. General Purpose
SSD (gp3) is a common default for many workloads; Provisioned IOPS SSD
is used when consistently high IOPS and low latency are required.
Throughput-oriented HDD options suit sequential workloads.

An EBS snapshot is a point-in-time backup stored by AWS. I would apply
lifecycle policies, encryption, retention, cross-Region or cross-account
copy where required, and regularly test restore procedures. A snapshot
is not a substitute for application-consistent backup planning.

### Q13. What is an AMI and how do you use it?

An Amazon Machine Image is a template used to launch EC2 instances. It
includes information such as the OS, software, and block device
mappings. I use hardened, versioned AMIs built through a controlled
pipeline, scan and patch them, and reference them from launch templates.
I avoid manually configuring every production instance because that
creates configuration drift.

### Q14. What is the difference between an On-Demand, Reserved Instance, Savings Plan, and Spot Instance?

-   **On-Demand:** Flexible usage with no long-term commitment.
-   **Reserved Instance:** A billing discount commitment for eligible
    usage, with defined attributes and term options.
-   **Savings Plans:** A commitment to a consistent amount of eligible
    compute usage per hour, offering flexibility depending on plan type.
-   **Spot:** Uses spare capacity at a discount but can be interrupted.

Use On-Demand for uncertain or short-lived workloads, commitments for
stable baseline usage, and Spot for fault-tolerant or interruptible
workloads.

------------------------------------------------------------------------

## 3. Networking: VPC, Subnets, Routing, and Connectivity

### Q15. Explain a VPC and its main components.

A VPC is a logically isolated network in AWS. Its main components
include:

-   CIDR block and optional secondary CIDRs.
-   Public and private subnets, each associated with an AZ.
-   Route tables.
-   Internet Gateway (IGW).
-   NAT Gateway or NAT instance for private-subnet outbound internet
    access.
-   Security Groups and Network ACLs.
-   VPC endpoints for private access to supported AWS services.
-   VPC Flow Logs for network traffic visibility.

I plan CIDR ranges carefully to avoid overlap with on-premises networks
and connected VPCs.

### Q16. What is the difference between a public and private subnet?

A subnet is considered public when its route table has a route to an
Internet Gateway. A private subnet does not have a direct route to an
IGW. Private instances can access the internet through a NAT Gateway if
outbound access is required, or access AWS services privately through
VPC endpoints.

A public IP alone does not make an instance reachable; route tables,
security groups, NACLs, and host firewalls must also permit traffic.

### Q17. Explain Internet Gateway and NAT Gateway.

-   **Internet Gateway:** Provides internet connectivity for resources
    with suitable public addressing and routing in a VPC.
-   **NAT Gateway:** Allows instances in private subnets to initiate
    outbound IPv4 connections to the internet while preventing
    unsolicited inbound connections from the internet.

For production, deploy NAT Gateways in multiple AZs when AZ-level
resilience is required and route each private subnet to the NAT Gateway
in its AZ. Consider cost and use VPC endpoints for supported AWS service
traffic.

### Q18. Security Group vs Network ACL?

  -----------------------------------------------------------------------
  Feature                 Security Group          Network ACL
  ----------------------- ----------------------- -----------------------
  Scope                   ENI/instance level      Subnet level

  State                   Stateful                Stateless

  Rules                   Allow rules             Allow and deny rules

  Return traffic          Automatically allowed   Must be explicitly
                          for permitted           allowed
                          connections             

  Evaluation              All applicable rules    Rules evaluated by
                                                  number, first match
  -----------------------------------------------------------------------

I normally use Security Groups as the primary workload-level firewall
and NACLs for coarse subnet-level controls where needed.

### Q19. An EC2 instance cannot connect to the internet. How do you troubleshoot?

I troubleshoot layer by layer:

1.  Confirm the instance state, OS network configuration, and DNS
    resolution.
2.  Check whether the subnet is public or private and inspect its route
    table.
3.  For a public instance, confirm an IGW route and public IPv4/EIP
    assignment.
4.  For a private instance, confirm the NAT Gateway is available, in a
    public subnet, and has a valid route to the IGW.
5.  Check Security Group outbound rules and NACL inbound/outbound rules,
    including ephemeral ports.
6.  Check host firewall, proxy settings, DNS resolver, and application
    configuration.
7.  Review VPC Flow Logs and relevant OS logs.
8.  Test connectivity to a known endpoint and port using tools such as
    `curl`, `nc`, `dig`, or `traceroute` where appropriate.

I would avoid opening all ports or allowing `0.0.0.0/0` broadly as a
troubleshooting shortcut.

### Q20. What is VPC Peering, and how is it different from Transit Gateway?

-   **VPC Peering:** Point-to-point connectivity between two VPCs. It is
    not transitive.
-   **Transit Gateway:** A hub-and-spoke service that connects multiple
    VPCs and on-premises networks through a central routing hub.

For a small number of VPCs, peering may be sufficient. For larger
environments with many VPCs and shared connectivity, Transit Gateway can
simplify network management. Plan route tables, segmentation, bandwidth,
and overlapping CIDRs.

### Q21. What is a VPC endpoint?

A VPC endpoint enables private connectivity from a VPC to supported AWS
services without requiring traffic to traverse the public internet.

-   **Gateway endpoint:** Used for S3 and DynamoDB.
-   **Interface endpoint:** Uses AWS PrivateLink and creates endpoint
    network interfaces in subnets for supported services.

I use endpoint policies and security controls to limit access and may
reduce NAT data-processing costs.

### Q22. How would you connect an on-premises data center to AWS?

Options include:

-   **Site-to-Site VPN:** Encrypted connectivity over the internet;
    often quicker to deploy.
-   **AWS Direct Connect:** Dedicated network connectivity for more
    predictable performance; it is not encrypted by default.
-   **Direct Connect plus VPN:** Can combine private connectivity with
    VPN encryption where required.
-   **Transit Gateway:** Can centralize connectivity across multiple
    VPCs and sites.

I would plan routing (BGP/static), redundant links, CIDR non-overlap,
failover, bandwidth, encryption, monitoring, and security boundaries.

------------------------------------------------------------------------

## 4. IAM and AWS Security

### Q23. Explain IAM users, groups, roles, and policies.

-   **User:** An identity for a person or workload requiring long-term
    credentials; prefer federation and roles where possible.
-   **Group:** A collection of IAM users to simplify permission
    assignment.
-   **Role:** An identity with permissions that can be assumed by
    trusted principals or AWS services.
-   **Policy:** A JSON document defining permissions.

For EC2 workloads, I use an instance profile and IAM role instead of
embedding access keys on the server.

### Q24. What is the principle of least privilege?

Grant only the permissions required to perform a specific job, on the
required resources, for the required period. Use scoped policies,
conditions, roles, permission boundaries, and periodic access reviews.
Avoid broad `AdministratorAccess` or `*` permissions in normal
workloads.

### Q25. How do you secure an AWS account?

1.  Enable MFA, especially for privileged identities.
2.  Use IAM Identity Center or federation for workforce access where
    appropriate.
3.  Avoid root-user access for daily work; secure root credentials and
    enable MFA.
4.  Apply least privilege and review unused permissions.
5.  Use AWS Organizations, SCPs, and separate accounts for workload
    isolation.
6.  Enable CloudTrail and centralize logs.
7.  Use GuardDuty, Security Hub, and Config according to requirements.
8.  Encrypt data with KMS and manage secrets in Secrets Manager or
    Parameter Store.
9.  Restrict network access and use private subnets/endpoints where
    possible.
10. Patch systems, scan images, back up data, and test incident
    response.

### Q26. How do you securely manage application secrets?

Use AWS Secrets Manager or Systems Manager Parameter Store rather than
storing passwords in source code, AMIs, user data, or plain-text
configuration. Grant access through IAM roles, encrypt with KMS, rotate
secrets where supported, and audit access. Ensure secrets are not
printed into logs or shell history.

### Q27. What is the difference between IAM policy and an SCP?

An IAM policy grants or limits permissions for an identity or resource.
An AWS Organizations Service Control Policy (SCP) sets the maximum
available permission boundary for accounts or organizational units. An
SCP does not grant permissions by itself; an IAM or resource policy must
still allow the action.

### Q28. How do you encrypt data in AWS?

-   **At rest:** Use service-managed encryption or customer-managed KMS
    keys for EBS, S3, RDS, and other supported services.
-   **In transit:** Use TLS/HTTPS and secure protocols.
-   **Key management:** Define key ownership, rotation, access policies,
    separation of duties, and audit controls.
-   **Backups:** Ensure snapshots and backup copies are encrypted and
    access-controlled.

I also verify that encryption settings meet compliance requirements
rather than assuming every service is encrypted automatically.

------------------------------------------------------------------------

## 5. EC2 Linux and Windows Systems Administration

### Q29. An EC2 Linux server is running slowly. How do you troubleshoot?

I first establish the impact and whether the issue is CPU, memory, disk,
network, or application-related.

Useful commands:

``` bash
uptime
top
htop
free -h
vmstat 1 5
iostat -xz 1 5
df -h
df -i
du -xhd1 /var 2>/dev/null | sort -h
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
ss -tulpn
journalctl -p err -b
dmesg -T | tail -100
```

Then I correlate OS findings with CloudWatch metrics, EBS
IOPS/throughput/queue length, network metrics, application logs, and
recent changes. I check for runaway processes, memory pressure, swap
activity, full filesystems, inode exhaustion, disk latency, connection
saturation, and dependency problems.

I make a change only after identifying the likely cause, and verify the
impact afterward.

### Q30. A Linux filesystem is full. What do you do?

1.  Confirm filesystem and inode usage with `df -h` and `df -i`.
2.  Find large directories with `du`; do not delete files blindly.
3.  Check log growth, temporary files, core dumps, container images, and
    application data.
4.  Rotate or safely truncate logs only using the approved process.
5.  Extend the EBS volume if capacity is genuinely insufficient, then
    grow the partition/filesystem as applicable.
6.  Confirm application health and set monitoring/retention to prevent
    recurrence.

Example:

``` bash
df -h
df -i
sudo du -xhd1 /var 2>/dev/null | sort -h
sudo journalctl --disk-usage
```

### Q31. How do you extend an EBS volume on Linux?

High-level process:

1.  Take or verify a backup/snapshot and confirm the change window.
2.  Modify the EBS volume size in AWS.
3.  Confirm the OS sees the new device size using `lsblk`.
4.  Grow the partition if the volume uses a partition.
5.  Grow the filesystem using the correct tool for its type.
6.  Verify with `lsblk`, `df -h`, and application checks.

Example commands vary by partition layout and filesystem:

``` bash
lsblk
sudo growpart /dev/nvme1n1 1       # example only: partition 1
sudo xfs_growfs /mountpoint        # XFS
sudo resize2fs /dev/nvme1n1p1      # ext4 example
df -h
```

Do not run both filesystem commands indiscriminately. Confirm the device
name, partition, and filesystem first. Some devices use NVMe names and
some layouts do not use a partition.

### Q32. How do you manage Linux services?

``` bash
sudo systemctl status nginx
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl enable nginx
sudo systemctl disable nginx
sudo journalctl -u nginx --since "30 minutes ago"
```

I check service status, dependencies, configuration syntax, ports,
permissions, logs, and recent changes. I validate configuration before
restarting production services.

### Q33. How do you patch Linux EC2 instances?

I use a controlled patch-management process:

1.  Inventory instances and classify criticality.
2.  Review applicable security updates and maintenance windows.
3.  Test patches in a non-production environment.
4.  Confirm AMI/snapshot backup and rollback approach.
5.  Use Systems Manager Patch Manager or an approved configuration tool.
6.  Patch in batches or rolling waves, preserving application capacity.
7.  Reboot when required and verify kernel, service, application, and
    monitoring health.
8.  Record compliance and exceptions.

### Q34. How do you troubleshoot SSH access to an EC2 Linux instance?

Check:

-   Instance state, status checks, and correct public/private address.
-   Route table, IGW/NAT/VPN/bastion path, and network ACL.
-   Security Group inbound TCP 22 from the approved source.
-   Host firewall and `sshd` service.
-   Correct username, key pair, file permissions, and `authorized_keys`.
-   OS logs such as `/var/log/secure`, `/var/log/auth.log`, and
    `journalctl -u sshd`.
-   Whether the instance is reachable through Systems Manager Session
    Manager as an alternative.

Do not expose SSH to the entire internet as a permanent fix. Prefer a
VPN, bastion with restricted access, or Session Manager.

### Q35. How do you troubleshoot a Windows EC2 instance?

I check EC2 status checks, reachability, CPU, memory, disk, network, and
Windows event logs. I verify RDP security group rules, NACLs, routes,
Windows Firewall, Remote Desktop Services, user permissions, and
domain/DNS connectivity. If RDP is unavailable, I consider Systems
Manager, EC2 Serial Console where supported, or approved recovery
procedures.

Useful PowerShell:

``` powershell
Get-Service
Get-EventLog -LogName System -Newest 100
Get-Volume
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
Get-NetTCPConnection
Test-NetConnection <hostname> -Port 3389
```

### Q36. How do you join Windows EC2 instances to an Active Directory domain?

Confirm network connectivity and DNS resolution to domain controllers,
time synchronization, required ports, and domain join permissions. Use
AWS Directory Service or the organization's AD infrastructure as
appropriate. Join through a controlled automation process, verify
computer account and domain policy application, and use least-privilege
service accounts. Avoid storing domain join credentials in scripts or
user data.

------------------------------------------------------------------------

## 6. Monitoring, Logging, and Incident Management

### Q37. CloudWatch vs CloudTrail?

-   **CloudWatch:** Metrics, alarms, logs, dashboards, and operational
    monitoring.
-   **CloudTrail:** Records AWS account/API activity, including who
    performed an action, what action occurred, and when.

For example, CloudWatch can alert on high EC2 CPU; CloudTrail can help
identify which identity modified a security group.

### Q38. What metrics do you monitor for EC2 and an application?

**EC2/infrastructure:**

-   CPU utilization and CPU credit metrics for burstable instances.
-   Network in/out and packet metrics.
-   EBS IOPS, throughput, latency, and queue length.
-   Status check failures.
-   Memory and filesystem usage through the CloudWatch Agent or another
    monitoring agent.

**Application:**

-   Request count, response latency, error rate, throughput.
-   ALB target health and 4xx/5xx responses.
-   Database CPU, connections, storage, latency, and replica lag where
    relevant.
-   Queue depth and message age.
-   Synthetic availability checks and business-level transaction
    success.

I define alarms around service-level objectives and user impact, not
just arbitrary CPU thresholds.

### Q39. An EC2 instance status check is failing. What do you do?

Distinguish **system status check** failures from **instance status
check** failures.

-   A system check failure may indicate an underlying AWS host or
    infrastructure issue. Review AWS Health and consider stop/start or
    recovery options according to the instance and workload.
-   An instance check failure may indicate OS or network configuration
    problems. Inspect system and console logs, boot diagnostics,
    filesystem, kernel, networking, and recent changes.

Protect data first, follow the recovery runbook, and verify application
health after recovery.

### Q40. How do you handle a production outage?

1.  Confirm impact, scope, start time, and affected services.
2.  Establish incident ownership and communication channel.
3.  Check dashboards, alerts, logs, traces, AWS Health, and recent
    deployments/changes.
4.  Stabilize the service first: rollback, fail over, scale, or isolate
    the failing component where appropriate.
5.  Communicate status and estimated next update to stakeholders.
6.  Validate recovery using user-facing checks and service metrics.
7.  Preserve evidence and document the timeline.
8.  Conduct a blameless post-incident review with root cause,
    contributing factors, and tracked preventive actions.

I prioritize restoring service safely over making speculative changes.

### Q41. What is the difference between metrics, logs, and traces?

-   **Metrics:** Numeric time-series measurements used for trends and
    alerting.
-   **Logs:** Timestamped records of events and diagnostic details.
-   **Traces:** End-to-end request journeys across distributed services,
    showing timing and dependencies.

Together they provide observability: metrics show that something is
wrong, logs provide detail, and traces help locate where latency or
failure occurs.

------------------------------------------------------------------------

## 7. Load Balancing, Auto Scaling, and Application Delivery

### Q42. ALB vs NLB vs Classic Load Balancer?

-   **Application Load Balancer:** Layer 7 HTTP/HTTPS load balancing
    with host/path routing and application-aware features.
-   **Network Load Balancer:** Layer 4 TCP/UDP/TLS use cases requiring
    high performance, low latency, or static IP support.
-   **Classic Load Balancer:** Older generation; generally use ALB or
    NLB for new designs unless a specific legacy requirement exists.

Choose based on protocol, routing needs, client behavior, and
application requirements.

### Q43. What is an Auto Scaling Group lifecycle?

An ASG maintains desired capacity by launching or terminating instances
based on configuration and policies. It uses launch templates, health
checks, scaling policies, and lifecycle hooks. I use lifecycle hooks
when an instance needs controlled initialization or draining before
termination, and I ensure application readiness is reflected in health
checks.

### Q44. Target tracking vs step scaling vs scheduled scaling?

-   **Target tracking:** Maintains a chosen metric near a target, such
    as average CPU or requests per target.
-   **Step scaling:** Adjusts capacity by different amounts based on
    alarm breach ranges.
-   **Scheduled scaling:** Changes capacity at known times.
-   **Predictive scaling:** Uses historical patterns to forecast
    capacity needs.

I select the policy based on workload behavior and validate it through
testing.

### Q45. What is the difference between a launch template and a launch configuration?

A launch template is the recommended, more capable option. It supports
versioning and a broader set of configuration options and can be reused
across services. Launch configurations are older and have limitations.
For new ASGs, I use launch templates.

------------------------------------------------------------------------

## 8. Databases, Backup, and Disaster Recovery

### Q46. RDS Multi-AZ vs Read Replica?

-   **Multi-AZ:** Primarily for availability and failover. A standby is
    maintained in another AZ depending on deployment type.
-   **Read replica:** Primarily for read scaling and potentially
    reporting workloads. Replication is generally asynchronous, so lag
    can occur.

A read replica is not automatically a substitute for a Multi-AZ
high-availability design.

### Q47. RDS vs DynamoDB?

-   **RDS/Aurora:** Relational database capabilities, SQL, joins, and
    transactional relational workloads.
-   **DynamoDB:** Managed NoSQL key-value/document database designed for
    high-scale, low-latency access when access patterns are well
    defined.

Choose based on data model, consistency, query patterns, scaling,
transactions, and operational needs.

### Q48. Explain RTO and RPO.

-   **RTO (Recovery Time Objective):** Maximum targeted time to restore
    a service after disruption.
-   **RPO (Recovery Point Objective):** Maximum targeted amount of data
    loss measured in time.

Example: An RTO of two hours means the service should be restored within
two hours; an RPO of 15 minutes means recovery should lose no more than
approximately 15 minutes of data.

### Q49. Explain AWS disaster recovery strategies.

From lower to generally higher cost and lower recovery time:

1.  **Backup and restore:** Restore infrastructure and data after an
    incident.
2.  **Pilot light:** Keep critical core components running and
    scale/restore the rest when needed.
3.  **Warm standby:** Maintain a scaled-down but functional environment.
4.  **Multi-site active/active:** Run workloads in multiple locations
    and route traffic between them.

The appropriate strategy depends on RTO, RPO, business criticality, data
replication, application architecture, and cost. Test failover and
failback procedures regularly.

### Q50. How do you back up EC2 and EBS?

Use AWS Backup or lifecycle policies to automate EBS snapshots and other
supported resource backups. Define schedules, retention, encryption,
cross-account/cross-Region copies, and recovery access. For
application-consistent backups, coordinate with the application or
database. Regularly test restores; a successful backup job does not
prove recoverability.

### Q51. How do you protect S3 data?

Use Block Public Access, least-privilege bucket policies, IAM controls,
encryption, versioning, lifecycle policies, and access
logging/monitoring as appropriate. For stronger protection, consider
Object Lock, replication, and cross-account backup copies. Review public
access and data-sharing requirements regularly.

------------------------------------------------------------------------

## 9. Infrastructure as Code, Automation, and Configuration Management

### Q52. What is Infrastructure as Code (IaC), and why use it?

IaC defines infrastructure in version-controlled files so environments
can be provisioned consistently and repeatably. It improves
reviewability, change tracking, disaster recovery, standardization, and
automation.

Common tools include Terraform, AWS CloudFormation, and AWS CDK. I use
code review, plan/change previews, state protection, modular design,
secrets handling, and controlled deployments.

### Q53. Terraform vs CloudFormation?

-   **Terraform:** Multi-cloud and provider-based; uses HCL and state.
-   **CloudFormation:** AWS-native declarative service with AWS resource
    integration and stack management.

The choice depends on organizational standards, multi-cloud needs, team
expertise, ecosystem, and governance. In either case, protect state or
stack access, review changes, and avoid unmanaged manual drift.

### Q54. How do you detect and manage configuration drift?

Use IaC as the source of truth, restrict manual changes, and regularly
compare deployed resources with declared configuration. CloudFormation
drift detection, AWS Config, Terraform plan, and policy/compliance tools
can help. Investigate drift before overwriting it, because an
out-of-band change may have been an emergency fix or may contain
important context.

### Q55. How do you automate routine operations?

I identify repeatable, low-risk tasks and automate them using Systems
Manager Automation/Run Command, Lambda, EventBridge, scheduled jobs, or
configuration management tools. I add logging, input validation,
least-privilege permissions, retries, idempotency, approval gates for
risky actions, and clear rollback steps.

### Q56. What is AWS Systems Manager and how do you use it?

Systems Manager provides fleet operations capabilities such as Session
Manager, Run Command, Patch Manager, Automation, Inventory, and
Parameter Store. I use it to manage instances without relying solely on
inbound SSH/RDP, run approved commands at scale, patch fleets, collect
inventory, and automate operational runbooks. Instances need the SSM
Agent, appropriate IAM permissions, and network access to Systems
Manager endpoints.

------------------------------------------------------------------------

## 10. Containers and Modern Infrastructure

### Q57. ECS vs EKS?

-   **ECS:** AWS-managed container orchestration with simpler AWS-native
    integration.
-   **EKS:** Managed Kubernetes control plane for teams requiring
    Kubernetes APIs, ecosystem, and portability patterns.

I choose based on operational expertise, application requirements,
platform standards, ecosystem, and the team's ability to operate the
data plane and workloads securely.

### Q58. EC2 vs Fargate?

-   **EC2 launch type/capacity:** You manage the underlying EC2
    capacity, giving more control over hosts and potentially more tuning
    options.
-   **Fargate:** Serverless compute for containers; AWS manages the
    underlying infrastructure, while you manage task/pod configuration
    and application operations.

Fargate can reduce host management overhead, while EC2 may be preferable
for specialized host requirements or particular cost/performance
profiles.

### Q59. How do you troubleshoot a container that keeps restarting?

Check container exit code, task/pod events, application logs, health
checks, resource limits, CPU/memory pressure, image version,
secrets/configuration, network dependencies, and startup timing. Compare
the last known good deployment and roll back if needed. In Kubernetes,
inspect `kubectl describe pod`, logs (including `--previous`), events,
probes, and resource usage.

------------------------------------------------------------------------

## 11. Cost Optimization and Governance

### Q60. How do you optimize AWS cost in a production environment?

1.  Use Cost Explorer and AWS Budgets to understand spend and set
    alerts.
2.  Apply cost allocation tags and account-level ownership.
3.  Right-size EC2, EBS, RDS, and other resources based on measured
    utilization.
4.  Scale down non-production resources outside working hours where
    appropriate.
5.  Use Savings Plans or Reserved Instances for predictable eligible
    baseline usage.
6.  Use Spot for interruptible workloads.
7.  Apply S3 lifecycle and retention policies.
8.  Review NAT Gateway, data transfer, load balancer, and log ingestion
    costs.
9.  Remove unattached EBS volumes, unused Elastic IPs, stale snapshots,
    and idle resources after ownership checks.
10. Review architecture and caching to reduce unnecessary compute and
    data transfer.

I avoid cost reductions that compromise agreed availability, security,
or recovery objectives.

### Q61. How do you control costs across multiple AWS accounts?

Use AWS Organizations and consolidated billing, account and workload
separation, cost allocation tags, Cost Explorer, Budgets, anomaly
detection, SCP guardrails, and centralized reporting. Define account
owners and budgets, and review high-cost services and data transfer
regularly.

------------------------------------------------------------------------

## 12. Experienced-Candidate Scenario Questions

### Q62. An application is returning HTTP 502 or 503 errors behind an ALB. How do you troubleshoot?

1.  Check ALB target health and target group health-check configuration.
2.  Review ALB access logs and CloudWatch metrics such as target
    response time and 5xx counts.
3.  Check application process status, application logs, and listening
    ports on targets.
4.  Verify Security Group rules between ALB and targets.
5.  Check CPU, memory, connection pools, thread pools, and dependency
    health.
6.  Confirm health-check path, protocol, timeout, success codes, and
    startup grace period.
7.  Review recent deployments, scaling events, and configuration
    changes.
8.  Restore service through rollback or capacity adjustment if
    necessary, then identify root cause.

### Q63. CPU is normal, but application response time is high. What could be wrong?

Possible causes include database latency, slow external APIs, disk I/O,
network latency, connection pool exhaustion, lock contention, garbage
collection, thread starvation, DNS delays, or an overloaded downstream
service. Use application traces, logs, database metrics, and host-level
I/O/network metrics to isolate the dependency.

### Q64. An EC2 instance is healthy, but the application is unavailable. What do you check?

Instance status checks only validate certain infrastructure and
reachability conditions; they do not guarantee application health. Check
the process/service, listening port, application logs, local health
endpoint, host firewall, target group health checks, dependencies,
certificates, DNS, and recent configuration or deployment changes.

### Q65. A deployment caused an outage. What is your response?

Stop further rollout, assess impact, and roll back to the last known
good version if that is the safest recovery action. Confirm
database/schema compatibility, feature flags, and infrastructure
changes. Validate service recovery, communicate status, preserve logs,
and perform a blameless review. Improve deployment safety with canary or
blue/green releases, automated tests, health gates, and rollback
automation.

### Q66. How would you migrate an on-premises application to AWS?

1.  Discover servers, dependencies, utilization, licensing, network
    flows, and data.
2.  Classify the migration strategy: rehost, replatform, refactor,
    repurchase, retain, or retire.
3.  Design the target VPC, IAM, security, connectivity, backup,
    monitoring, and DR.
4.  Build a landing zone and automate infrastructure.
5.  Plan data migration and synchronization using suitable tools.
6.  Test application functionality, performance, security, and recovery.
7.  Execute cutover with a rollback plan and stakeholder communication.
8.  Decommission old infrastructure only after sign-off and retention
    checks.

### Q67. How do you design a multi-account AWS environment?

Use AWS Organizations with accounts separated by environment, business
unit, or security boundary. Establish a landing zone, centralized
identity, logging and security accounts, shared network services where
appropriate, SCP guardrails, standard IAM roles, centralized audit,
tagging, budgets, and IaC-based account vending. Keep production blast
radius separate from development and experimentation.

### Q68. How do you respond to a suspected compromised EC2 instance?

Follow the organization's incident response process. Isolate the
instance using approved network controls while preserving evidence; do
not casually terminate or modify it before forensic requirements are
understood. Review GuardDuty findings, CloudTrail, VPC Flow Logs,
system/application logs, IAM activity, and related resources. Rotate
potentially exposed credentials, assess persistence and lateral
movement, rebuild from a trusted image where appropriate, and document
containment, eradication, and recovery.

### Q69. How do you troubleshoot intermittent network connectivity between two VPCs?

Check route tables in both directions, peering/TGW attachments and route
propagation, overlapping CIDRs, Security Groups, NACLs, host firewalls,
DNS, and application ports. Use VPC Flow Logs, Reachability Analyzer,
and packet-level tests where possible. Confirm return routes; asymmetric
routing is a common cause.

### Q70. How do you ensure a production change is safe?

Use a change record with impact and risk assessment, peer review, tested
implementation steps, pre-checks, maintenance window if needed,
communication, backup/rollback plan, and post-change validation. Prefer
small, reversible changes and automate repeatable deployments. Define
success criteria before starting.

------------------------------------------------------------------------

## 13. Quick Command Reference

### Linux

``` bash
# CPU, memory, load
uptime
top
free -h
vmstat 1 5

# Disk and filesystem
df -h
df -i
lsblk
mount
sudo du -xhd1 /var 2>/dev/null | sort -h

# Processes and services
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
systemctl status <service>
journalctl -u <service> --since "1 hour ago"

# Network and ports
ip addr
ip route
ss -tulpn
curl -Iv https://example.com
dig example.com
nc -vz <host> <port>

# Logs and kernel messages
tail -f /var/log/<application>.log
journalctl -p err -b
dmesg -T | tail -100
```

### Windows PowerShell

``` powershell
Get-Service
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
Get-Volume
Get-NetIPConfiguration
Get-NetTCPConnection
Test-NetConnection <hostname> -Port 443
Get-WinEvent -LogName System -MaxEvents 100
```

### AWS CLI examples

``` bash
# Describe instances
aws ec2 describe-instances --region <region>

# Check instance status
aws ec2 describe-instance-status \
  --instance-ids <instance-id> \
  --include-all-instances

# List security groups
aws ec2 describe-security-groups --region <region>

# List EBS volumes
aws ec2 describe-volumes --region <region>

# Check Auto Scaling groups
aws autoscaling describe-auto-scaling-groups --region <region>

# Check target health
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn> \
  --region <region>

# Check CloudTrail events
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=AuthorizeSecurityGroupIngress \
  --region <region>
```

Use an approved AWS CLI profile or role, verify the target account and
Region before making changes, and avoid placing credentials directly in
commands.

------------------------------------------------------------------------

## 14. Key Differences to Memorize

  -----------------------------------------------------------------------
  Topic                               Key distinction
  ----------------------------------- -----------------------------------
  High availability vs fault          HA reduces downtime; fault
  tolerance                           tolerance aims to continue
                                      operation despite component failure

  Horizontal vs vertical scaling      Add more instances vs increase the
                                      size of an instance

  ALB vs NLB                          Layer 7 HTTP-aware routing vs Layer
                                      4 network transport

  Security Group vs NACL              Stateful ENI-level control vs
                                      stateless subnet-level control

  EBS vs EFS vs S3                    Block vs shared file vs object
                                      storage

  Multi-AZ vs read replica            Availability/failover vs read
                                      scaling

  CloudWatch vs CloudTrail            Operational metrics/logs/alarms vs
                                      API activity audit

  NAT Gateway vs Internet Gateway     Private-subnet outbound internet
                                      access vs VPC internet connectivity

  VPC Peering vs Transit Gateway      Point-to-point, non-transitive vs
                                      central hub connectivity

  RTO vs RPO                          Recovery time target vs acceptable
                                      data-loss window

  Backup vs replication               Recoverable historical copy vs copy
                                      of current data; replication can
                                      copy corruption/deletion

  IAM role vs access key              Temporary assumed identity vs
                                      long-term credential

  AMI vs snapshot                     Instance launch template/image vs
                                      EBS volume point-in-time backup
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 15. How to Answer Like an Experienced Candidate

For each scenario, structure your response:

1.  **Clarify requirements:** Users, workload, peak load, latency,
    availability, compliance, RTO/RPO, budget.
2.  **Explain the design or diagnosis:** Walk through the request/data
    path or troubleshooting layers.
3.  **Discuss failure modes:** AZ failure, instance failure, dependency
    failure, bad deployment, credential exposure.
4.  **Cover security:** Identity, network boundaries, encryption,
    secrets, audit.
5.  **Cover operations:** Monitoring, alerting, patching, automation,
    runbooks, ownership.
6.  **Cover trade-offs:** Cost, complexity, performance, operational
    effort.
7.  **Validate:** Load tests, failover tests, restore tests, security
    tests, and post-change checks.

### Strong phrases to use when they are accurate

-   "I would validate that assumption with metrics and a controlled
    test."
-   "I would identify the blast radius before making a production
    change."
-   "I would check both the forward and return network paths."
-   "I would preserve evidence and follow the incident response
    process."
-   "I would define RTO and RPO with the business rather than assume
    them."
-   "I would automate the repeatable steps and keep a documented
    rollback."
-   "I would verify recoverability by performing restore tests."
-   "I would use least privilege and temporary role credentials rather
    than embedded access keys."

### Prepare 5 real examples from your experience

Before the interview, prepare concise STAR-format examples (Situation,
Task, Action, Result) for:

1.  A major production incident you diagnosed and resolved.
2.  A performance or capacity issue you improved.
3.  A security or compliance improvement you implemented.
4.  An automation or cost-optimization project you delivered.
5.  A migration, upgrade, patching, or disaster-recovery exercise you
    led.

For each example, be ready to explain the scale, your personal
contribution, tools used, risks, validation, and measurable outcome. Do
not claim experience with a service or task you have not actually used.

------------------------------------------------------------------------

## 16. Final 10-Minute Revision Checklist

-   [ ] Explain VPC, public/private subnets, route tables, IGW, NAT, SG,
    and NACL.
-   [ ] Explain EC2, AMI, EBS, snapshots, instance types, and pricing
    models.
-   [ ] Explain ALB/NLB, Auto Scaling, health checks, and scaling
    policies.
-   [ ] Explain IAM roles, least privilege, MFA, KMS, and Secrets
    Manager.
-   [ ] Explain CloudWatch, CloudTrail, Config, GuardDuty, and Systems
    Manager.
-   [ ] Explain RDS Multi-AZ, read replicas, S3, EFS, and DynamoDB.
-   [ ] Explain backup, restore, RTO, RPO, and DR strategies.
-   [ ] Troubleshoot CPU, memory, disk, network, SSH/RDP, and
    application outages.
-   [ ] Explain IaC, Terraform/CloudFormation, patching, and automation.
-   [ ] Prepare five genuine production examples with clear outcomes.

**Final interview reminder:** Do not answer every scenario by naming
more AWS services. Explain why each service is needed, what failure it
addresses, how you will monitor it, how you will secure it, and how you
will prove it works.

------------------------------------------------------------------------

## 17. Additional AWS Services and Scenario Questions

> The following questions extend the core guide. Where a topic overlaps
> with an earlier answer, this section adds service-specific depth or an
> interview scenario rather than repeating the entire explanation.

### Q71. Your application needs to process real-time streaming data from various sources. What AWS service can help?

**Answer:**

I would use **Amazon Kinesis Data Streams** to ingest continuous events
from applications, IoT devices, and transaction systems. I could process
records with AWS Lambda for event-driven workloads or Amazon Managed
Service for Apache Flink for stateful, complex stream processing. The
results could be delivered to S3, DynamoDB, or OpenSearch depending on
the use case. I would design shard/throughput capacity, partition keys,
retention, replay, error handling, and consumer scaling around expected
traffic. For simpler delivery-focused use cases, I would also evaluate
Kinesis Data Firehose.

### Q72. Your organization needs to analyze very large datasets and run complex queries. What AWS service can help?

**Answer:**

I would evaluate **Amazon EMR** for managed big-data processing with
frameworks such as Apache Spark and Hadoop. For example, application
logs stored in S3 could be processed in parallel using EMR and Spark.
The cluster can be sized for the workload and terminated or scaled down
when processing is complete. I would also compare the operational model
and query requirements with services such as Athena, Glue, and
Redshift: EMR is useful when the team needs control over supported
processing frameworks, while serverless query or data warehouse services
may be simpler for other workloads. I would include data format,
partitioning, encryption, access control, and cost-per-job in the design.

### Q73. You want to automate deployment and scaling of containerized applications. What AWS service can you use?

**Answer:**

I would use **Amazon EKS** when Kubernetes APIs and ecosystem are
required. EKS manages the Kubernetes control plane; I would still plan
for worker capacity, networking, add-ons, upgrades, security, and
workload operations. Kubernetes Deployments manage replicas, the
Horizontal Pod Autoscaler scales pods using configured metrics, and
Karpenter or EKS Auto Mode can help provision compute capacity. I would
store images in ECR, expose services through an ALB using the AWS Load
Balancer Controller where appropriate, and monitor workloads with
CloudWatch and Kubernetes observability tools. If Kubernetes is not a
requirement, I would compare ECS with Fargate because it may reduce
platform complexity.

### Q74. How can IAM help with compliance and auditability?

**Answer:**

I would apply least-privilege policies, role-based access, MFA, and
federated workforce access. Workloads should use IAM roles and temporary
credentials rather than long-lived access keys wherever possible. I
would use CloudTrail to audit API activity, IAM Access Analyzer to
identify unintended external or public access, AWS Config to evaluate
resource configuration against rules, and AWS Audit Manager to help
collect evidence for supported compliance frameworks. I would also
review SCPs, permission boundaries, access reviews, and centralized log
retention. IAM is one part of compliance; it does not by itself prove
that an entire workload is compliant.

### Q75. Your application has unpredictable traffic. How do you automatically adjust EC2 capacity?

**Answer:**

I would configure an EC2 Auto Scaling Group with minimum, desired, and
maximum capacity, using a launch template and subnets across multiple
Availability Zones. I would choose a scaling signal that reflects the
workload: average CPU, ALB requests per target, or a custom application
metric. Target tracking is a good starting point for many workloads,
but thresholds must be validated through load testing. An ALB distributes
requests across healthy targets; the ASG is what launches and terminates
instances. I would also configure health checks, cooldown/warm-up
behavior, scale-in protection where needed, and sufficient baseline
capacity because new instances take time to become ready.

### Q76. Explain VPC peering and its limitations.

**Answer:**

VPC Peering creates private connectivity between two VPCs using private
IP addresses. It can connect VPCs in the same or different AWS accounts
and, where supported, across Regions. It does not require an Internet
Gateway, NAT Gateway, or VPN for the VPC-to-VPC path. However, peering is
**non-transitive**: a VPC cannot use one peering connection to route
through another VPC to reach a third. CIDR ranges must not overlap, and
routes and security rules must be configured on both sides. For many-VPC
hub-and-spoke connectivity, I would evaluate Transit Gateway instead.

### Q77. Your organization has strict data-retention requirements. How would you archive data cost-effectively?

**Answer:**

I would use Amazon S3 storage classes such as **S3 Glacier Flexible
Retrieval** or **S3 Glacier Deep Archive** for data with infrequent or
rare access, based on retrieval-time and cost requirements. S3 Lifecycle
policies can transition objects automatically as they age. I would
configure retention and deletion rules carefully and consider S3 Object
Lock in compliance mode or governance mode when immutable retention is
required. I would also define versioning, encryption, legal-hold
procedures, retrieval testing, and restore costs. Glacier storage
classes have different retrieval characteristics, so they should not be
selected solely on storage price.

### Q78. How do you automate server configuration management and maintain consistency across EC2 instances?

**Answer:**

I would use **AWS Systems Manager State Manager** to associate desired
configuration documents with managed instances and maintain a
consistent state. For example, I could enforce software installation,
agent configuration, or security settings across a fleet. I would use
Run Command for controlled remote execution, Patch Manager for OS
patching, Inventory for visibility, and compliance reporting to identify
instances that do not meet the baseline. The instances need a healthy
SSM Agent, suitable IAM permissions, and connectivity to Systems Manager
endpoints. For complex configuration-as-code requirements, I would also
consider tools such as Ansible or image baking.

### Q79. How would you establish secure connectivity between AWS and remote branch offices?

**Answer:**

I would use **AWS Site-to-Site VPN**, which establishes encrypted IPsec
tunnels between customer network equipment and an AWS virtual private
gateway or Transit Gateway. Each connection provides two tunnels for
availability. I would configure BGP where supported, define non-
overlapping network ranges, validate routes in both directions, and
monitor tunnel state and traffic. For multiple branches, Transit Gateway
can centralize connectivity and routing. I would design redundant
customer gateways and independent network paths where the business
requires stronger resilience.

### Q80. How can EC2 instances securely retrieve credentials and application configuration?

**Answer:**

I would attach an instance profile with a least-privilege IAM role and
retrieve configuration from Systems Manager Parameter Store. For
sensitive credentials that need managed rotation, I would use AWS
Secrets Manager. I would encrypt sensitive values with AWS KMS, scope
resource permissions to the required parameters or secrets, and audit
access with CloudTrail. Applications should retrieve values at runtime
or through a controlled refresh mechanism rather than embedding secrets
in source code, AMIs, or user data. I would also avoid logging secret
values and plan for rotation behavior so applications can reconnect
safely.

### Q81. A relational database has complex queries and performance problems. How would you investigate?

**Answer:**

I would use CloudWatch and **Database Insights** (where supported for
the database engine and deployment) to examine database load, waits,
resource utilization, and expensive SQL. I would review query execution
plans, indexes, locks, connection counts, storage throughput, and
replica lag. I would tune queries and indexes first, then consider
connection pooling, caching with ElastiCache, or read replicas for
read-heavy workloads. I would validate improvements against application
latency and throughput rather than relying on a single database metric.

### Q82. How would you implement disaster recovery for an on-premises data center?

**Answer:**

I would begin by defining business-approved RTO and RPO for each
workload. AWS Backup can centralize backup policies for supported AWS
resources, while Storage Gateway can integrate on-premises environments
with AWS storage services for suitable use cases. For server-level
replication and recovery with low RPO/RTO objectives, I would evaluate
AWS Elastic Disaster Recovery. I would protect backup copies with
appropriate encryption, access controls, retention, and cross-account or
cross-Region isolation. Most importantly, I would regularly test
recovery, application dependencies, DNS/network cutover, and failback;
a configured backup or replication job is not proof of recoverability.

### Q83. You need serverless, real-time processing for IoT devices. What AWS services would you use?

**Answer:**

I would use **AWS IoT Core** to securely connect devices and ingest
messages using protocols such as MQTT. IoT Rules can route messages to
Lambda for event processing or to other supported destinations. Lambda
could validate readings, transform payloads, detect simple conditions,
and write results to DynamoDB or S3. SNS can notify subscribers when an
alert condition is met. I would design device identity and certificate
lifecycle, topic permissions, message validation, retries, dead-letter
handling, throttling, and monitoring. For more complex stream analytics,
I would evaluate Kinesis Data Streams and Managed Service for Apache
Flink.

### Q84. How would you implement CI/CD on AWS?

**Answer:**

I would use **AWS CodePipeline** to orchestrate the delivery workflow,
with a source provider, CodeBuild for build and test stages, and an
appropriate deployment target such as CodeDeploy, ECS, EKS, or
CloudFormation. I would add automated unit, integration, security, and
artifact checks, and use manual approval or policy gates for production
where required. Deployment strategies such as rolling, canary, or
blue/green releases reduce risk. I would store artifacts securely,
restrict pipeline roles, keep deployment definitions in version control,
and monitor pipeline outcomes and application health after release.

------------------------------------------------------------------------

## 18. Final Additions to the Revision Checklist

-   [ ] Explain Kinesis Data Streams, Firehose, Lambda, and Managed
    Service for Apache Flink use cases.
-   [ ] Compare EMR with Athena, Glue, and Redshift at a high level.
-   [ ] Explain EKS control-plane management versus worker and workload
    responsibilities; compare EKS with ECS/Fargate.
-   [ ] Explain IAM, CloudTrail, Access Analyzer, Config, and Audit
    Manager as complementary governance capabilities.
-   [ ] Explain VPC peering limitations and when Transit Gateway is a
    better fit.
-   [ ] Explain S3 Glacier retrieval trade-offs and Object Lock.
-   [ ] Explain State Manager, Run Command, Patch Manager, and SSM
    prerequisites.
-   [ ] Explain Site-to-Site VPN tunnels, routing, and redundancy.
-   [ ] Explain Parameter Store versus Secrets Manager and safe runtime
    secret retrieval.
-   [ ] Explain IoT Core message routing and CodePipeline CI/CD stages.
