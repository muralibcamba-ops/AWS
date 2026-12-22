# AWS EC2 – Interview Questions and Answers

## 1. What is Amazon EC2?

- Amazon EC2 (Elastic Compute Cloud) is a web service that provides resizable compute capacity in the cloud.
- It allows users to launch virtual servers called instances and scale them as needed.

## 2. What is an EC2 instance?

- An instance is a virtual server launched within the Amazon EC2 environment.
- It includes compute capacity, memory, storage, and networking capabilities.

## 3. How do you choose the right EC2 instance type for your application?

Consider the following requirements:

- CPU
- Memory
- Storage
- Network performance

AWS provides different instance families for different workloads:

| Instance Category | Purpose | Examples |
|---|---|---|
| General Purpose | Balanced CPU, memory, and networking. Suitable for web and application servers. | T3, M7 |
| Compute Optimized | CPU-intensive workloads such as batch processing and scientific computing. | C7 |
| Memory Optimized | Databases, in-memory caches, and real-time analytics. | R7, X8 |
| Storage Optimized | Workloads requiring high-performance local storage. | I7, D3 |
| Accelerated Computing | Machine learning, AI, graphics processing, and scientific workloads. | G, P, Inf |

## 4. What is an Amazon Machine Image (AMI)?

- An AMI is a preconfigured virtual machine image used to create EC2 instances.
- It includes the operating system, application software, and required configurations.
- We can use an AMI to launch multiple EC2 instances with a consistent configuration.

## 5. How can you secure your EC2 instances?

- Use Security Groups to control inbound and outbound traffic.
- Use Network ACLs to control traffic at the subnet level.
- Attach IAM roles to provide secure AWS service access.
- Enable encryption for data at rest and in transit.
- Apply OS security patches regularly.
- Restrict SSH/RDP access to trusted source IP addresses.
- Use AWS Systems Manager for secure instance management.

## 6. Explain the difference between a Security Group and a Network ACL.

**Security Group:**

- A Security Group is stateful because it tracks network connections.
- If inbound traffic is allowed, the corresponding return traffic is automatically allowed.
- It acts as a virtual firewall at the network interface level.
- It supports allow rules only.

**Network ACL:**

- A Network ACL is stateless because it does not track connection state.
- Inbound and outbound traffic are evaluated independently.
- If inbound traffic is allowed, the corresponding outbound return traffic must also be allowed.
- It operates at the subnet level.
- It supports both allow and deny rules.

## 7. What is an Elastic IP address?

- An Elastic IP is a static public IPv4 address designed for dynamic cloud computing.
- It can be associated with an EC2 instance or network interface.
- It allows us to remap the public IP address to another instance when required.
- Elastic IPs are Region-specific.

## 8. How can you scale EC2 instances based on demand?

- Use Amazon EC2 Auto Scaling to automatically increase or decrease the number of EC2 instances.
- Configure scaling policies based on metrics such as CPU utilization, network traffic, or application demand.
- Auto Scaling maintains the desired number of instances in an Auto Scaling Group.

## 9. What is EC2 instance metadata?

- Instance metadata provides information about a running EC2 instance.
- It can be accessed from inside the instance through the Instance Metadata Service (IMDS).
- Metadata includes:
  - Instance ID
  - AMI ID
  - Instance type
  - Private IP address
  - Availability Zone
  - Network configuration
  - IAM role information
- The metadata service uses the link-local IP address `169.254.169.254`.
- AWS supports IMDSv1 and IMDSv2. IMDSv2 is recommended because it uses session tokens.

**Example commands:**

```bash
# Retrieve instance metadata
curl http://169.254.169.254/latest/meta-data/

# Retrieve instance ID using IMDSv2
TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")

curl -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id
```

## 10. Can you attach an EBS volume to multiple EC2 instances simultaneously?

- Normally, an EBS volume can be attached to only one EC2 instance at a time.
- However, certain Provisioned IOPS SSD volumes (io1/io2) support EBS Multi-Attach.
- Multi-Attach allows the same volume to be attached to multiple instances within the same Availability Zone.
- The application and filesystem must support concurrent access. A cluster-aware filesystem or suitable application-level coordination is required.

## 11. What is the difference between On-Demand, Reserved, and Spot Instances?

**On-Demand Instances:**

- Pay-as-you-go pricing.
- No long-term commitment.
- Suitable for workloads with unpredictable demand.

**Reserved Instances:**

- Provide discounted pricing in exchange for a 1-year or 3-year commitment.
- Suitable for predictable workloads.

**Spot Instances:**

- Use spare AWS EC2 capacity at discounted prices.
- Can be interrupted by AWS when capacity is needed.
- Suitable for fault-tolerant workloads such as batch processing and distributed jobs.

## 12. How can you move an EC2 instance from one Region to another?

EC2 instances are Region-specific, so we cannot directly move an instance between Regions.

I would follow these steps:

1. Create an AMI from the source EC2 instance.
2. Copy the AMI to the destination Region.
3. Launch a new EC2 instance using the copied AMI.
4. Recreate the required VPC, subnet, route tables, Security Groups, IAM roles, and other dependencies.
5. Copy or replicate persistent application data.
6. Allocate a new Elastic IP if required, because Elastic IPs are Region-specific.
7. Update DNS records or the load-balancing configuration.
8. Validate the application in the destination Region before switching production traffic.

## 13. An EC2 application is running in us-east-1. It stores files on EBS and uses RDS. You need to migrate it to us-west-2 with minimum downtime. How would you approach it?

**Approach:**

1. Identify the application dependencies and create the required infrastructure in the target Region.
2. Create an AMI of the source EC2 instance and copy it to us-west-2.
3. Create EBS snapshots and copy them to the destination Region.
4. For the RDS database, configure a suitable cross-Region replication mechanism, such as a cross-Region read replica where supported.
5. Replicate S3 data using S3 Cross-Region Replication if applicable.
6. Test the target application using replicated data.
7. During the final cutover:
   - Stop or temporarily restrict application writes.
   - Allow database replication to catch up.
   - Promote the RDS read replica.
   - Start the application in the destination Region.
   - Update DNS or the load-balancing layer to direct traffic to the new environment.
8. Validate application functionality and monitor the new environment.

## 14. What is an instance profile, and how is it used?

- An instance profile is a container for an IAM role.
- It allows us to associate an IAM role with an EC2 instance.
- The EC2 instance can then securely access AWS services without storing access keys on the server.

**Example:** An EC2 instance can use an IAM role to access S3 buckets or Systems Manager.

## 15. Can you change the instance type of a running EC2 instance?

- Yes, but an EBS-backed EC2 instance normally needs to be stopped first.
- Steps:
  1. Stop the EC2 instance.
  2. Select **Change instance type**.
  3. Choose the required instance type.
  4. Start the instance again.
- This changes compute resources such as CPU and memory while retaining the EBS-backed data.

## 16. Explain the concept of EBS snapshots.

- An EBS snapshot is a point-in-time backup of an EBS volume.
- It can be used to:
  - Back up data.
  - Restore an EBS volume.
  - Create new EBS volumes.
  - Migrate data between Availability Zones or Regions by copying snapshots.
- EBS snapshots are stored in AWS-managed storage.

## 17. How can you ensure high availability for EC2 instances?

- Deploy EC2 instances across multiple Availability Zones within a Region.
- Place instances behind an Elastic Load Balancer.
- Use an Auto Scaling Group to maintain the desired number of instances.
- Configure health checks to detect unhealthy instances.
- Maintain backups and a recovery strategy.

## 18. What is the difference between Instance Store and EBS?

**Instance Store:**

- Temporary, locally attached storage physically connected to the EC2 host.
- Provides high-performance storage.
- Ephemeral in nature; data may be lost when the instance is stopped, terminated, or moved to another host.
- Suitable for cache, temporary files, and scratch data.

**EBS:**

- Persistent, network-attached block storage.
- Suitable for operating systems, applications, and databases.
- Volumes can be detached and reattached to compatible instances.
- Supports resizing and backups through snapshots.

## 19. What is the role of User Data when launching an EC2 instance?

- EC2 User Data is a bootstrap script or configuration provided during instance launch.
- It automates initial instance configuration.
- Common use cases include:
  - Installing packages.
  - Configuring services.
  - Creating directories and users.
  - Deploying applications.
  - Starting services.
- On Linux, User Data is commonly processed by cloud-init during the initial boot.
- It is useful when launching instances through automation tools such as Terraform.

**Example User Data script:**

```bash
#!/bin/bash

dnf install -y nginx
systemctl enable nginx
systemctl start nginx
```

## 20. Can you share an AMI with other AWS accounts?

Yes. An AMI can be shared with other AWS accounts.

Methods include:

- Granting launch permissions to specific AWS account IDs.
- Sharing with accounts within an AWS Organization using supported sharing mechanisms.
- Making an AMI public, when appropriate.

**Important:** For encrypted AMIs, the destination account must also have permission to use the associated KMS key.

## 21. What is the default limit on the number of EC2 instances you can launch in an AWS Region?

- There is no single fixed instance-count limit applicable to every EC2 instance type.
- I would check EC2 Service Quotas for the specific Region and instance family.
- Important constraints include:
  - On-Demand vCPU quotas.
  - Spot Instance quotas.
  - Subnet IP address availability.
  - EBS quotas.
  - Security Group and network interface limits.
- If the required quota is higher than the current limit, I would request an increase through AWS Service Quotas.

## 22. How can you access a Linux-based EC2 instance if you lose the private key?

- The original private key cannot be downloaded again from AWS.
- I would first check whether an alternative access mechanism is available, such as AWS Systems Manager Session Manager.
- If SSM is not configured, I would follow an approved recovery procedure.

**Scenario:**

You have a production Linux EC2 instance. The administrator accidentally deleted the SSH private key, and SSM is not configured. How will you recover access?

**Recovery procedure:**

1. Generate a new SSH key pair.
2. Stop the affected EC2 instance.
3. Detach its root EBS volume.
4. Attach the volume to a temporary helper EC2 instance.
5. Mount the filesystem.
6. Add the public key corresponding to the new private key to the appropriate user's `~/.ssh/authorized_keys` file.
7. Verify ownership and permissions.
8. Unmount and detach the volume from the helper instance.
9. Reattach it to the original instance.
10. Start the original instance and test SSH access.

**Important considerations:**

- If the instance is instance store-backed or has instance store volumes containing data, that data is lost when the instance is stopped. Back up required data first.
- Stopping and starting an instance can change its public IPv4 address. Use an Elastic IP when a persistent public IP is required.
- Ensure the recovery procedure is approved and that the root volume is handled securely.

## 23. What is the use of AMIs for EC2 instances?

- AMI stands for Amazon Machine Image.
- It is a template containing the information required to launch an EC2 instance.
- It includes the operating system, applications, configurations, and root volume information.
- We can use an AMI to launch multiple EC2 instances with a consistent configuration.

**Scenario:**

You have configured an EC2 server with your company's standard packages, monitoring agent, security configuration, and application dependencies. You need to launch 50 identical servers. What would you do?

**Answer:**

- I would create a Golden AMI from the properly configured EC2 instance.
- I would use that AMI to launch the required 50 instances.
- For production environments, I could integrate the AMI with an Auto Scaling Group so that new instances are automatically launched from the approved image.
- This provides consistency and reduces manual configuration.

## 24. Explain the concept of an EC2 instance's root device and block devices.

- **Root device:** The main storage device used by an EC2 instance to boot the operating system.
- **Block devices:** Additional storage volumes that can be attached to an EC2 instance for storing application and other data.

## 25. How does CloudWatch help in monitoring EC2 instances?

- Amazon CloudWatch is AWS's monitoring and observability service.
- It collects EC2 metrics such as:
  - CPU utilization.
  - Network traffic.
  - Disk read/write operations.
  - Status check metrics.
- The CloudWatch Agent can collect additional OS-level metrics such as memory and filesystem utilization.
- It can also collect application and system logs.
- We can create CloudWatch alarms based on defined thresholds.
- Alarms can send notifications through SNS or trigger automated actions such as Auto Scaling.
- CloudWatch dashboards help visualize infrastructure health and performance.

**Scenario:**

Your EC2 server's CPU suddenly reaches 95%. How would you detect and respond?

**Answer:**

1. Monitor the instance using CloudWatch, particularly the `CPUUtilization` metric.
2. Create a CloudWatch alarm with an appropriate threshold and evaluation period.
3. Configure the alarm to send an SNS notification to the operations team.
4. Investigate the instance using OS-level commands and logs.
5. Identify the process consuming high CPU and check application health.
6. If the workload is expected and the application is behind an Auto Scaling Group, use a scaling policy to add capacity when required.

## 26. Can you resize an EBS volume attached to a running EC2 instance?

Yes. Amazon EBS supports Elastic Volumes, which allows us to increase the size of a volume while it is attached to a running EC2 instance, subject to volume and OS support.

After modifying the EBS volume, we must also extend the partition, if required, and filesystem inside the operating system.

**Scenario:**

Your production EC2 server is running out of disk space. There is no maintenance window available. What would you do?

**Answer:**

1. Verify whether the issue is filesystem capacity, inode exhaustion, or an application-level problem.

```bash
df -h
df -i
lsblk
```

2. If additional capacity is required, increase the EBS volume size using the AWS Console or CLI.
3. Verify that the EBS modification has completed.
4. Extend the partition if required.
5. Grow the filesystem using the appropriate command.

**For XFS:**

```bash
xfs_growfs /
```

**For ext4:**

```bash
resize2fs /dev/nvme1n1p1
```

6. Verify the available capacity.

```bash
df -h
```

7. Monitor the application to ensure normal operation.

**Note:** The device name and filesystem mount point must be identified correctly before running resize commands.

## 27. What is the difference between horizontal and vertical scaling?

**Horizontal Scaling:**

- Adding more EC2 instances to distribute the workload.
- Commonly implemented using Auto Scaling Groups and Load Balancers.
- Example: Increasing the number of instances from 2 to 5.

**Vertical Scaling:**

- Increasing the CPU, memory, or other resources of an existing EC2 instance.
- Usually requires stopping the instance before changing its instance type.
- Example: Changing an instance from `t3.medium` to `m7.large`.

## 28. How does EC2 Auto Scaling work with CloudWatch?

- EC2 Auto Scaling can use CloudWatch metrics to determine when to scale instances.
- Scaling policies can be configured based on metrics such as CPU utilization.
- When the defined conditions are met, Auto Scaling launches or terminates instances.
- It helps maintain the desired capacity and handle changes in application demand.

**Example:** If average CPU utilization remains above 70%, a scaling policy can increase the desired capacity of the Auto Scaling Group.

## 29. What is the significance of an Elastic Network Interface (ENI)?

- An Elastic Network Interface (ENI) is a virtual network interface for an EC2 instance.
- It acts like a virtual network card.
- An ENI contains network information such as:
  - Private IP addresses.
  - Secondary private IP addresses.
  - IPv6 addresses.
  - MAC address.
  - Elastic IP association.
  - Security Groups.
  - Subnet and VPC information.
- An EC2 instance can have multiple ENIs, depending on its instance type.
- Each ENI can have multiple private IP addresses.
- The primary ENI has a primary private IP address, while additional addresses are called secondary private IP addresses.
- Secondary ENIs are useful for traffic separation and certain failover scenarios because they can be moved between compatible instances, subject to AWS restrictions.

## 30. Can you attach an IAM role to an existing EC2 instance?

Yes. We can attach or replace an IAM role on an existing EC2 instance using the AWS Management Console, AWS CLI, or SDKs.

- The instance does not need to be stopped.
- The IAM role is made available to the instance through an instance profile.
- Applications can use the temporary credentials provided by the role to access AWS services securely.

**Example:** Attach an IAM role to an EC2 instance to allow it to access an S3 bucket without storing AWS access keys on the server.

---

## Quick Revision – Important EC2 Concepts

| Concept | Key Point |
|---|---|
| AMI | Template used to launch EC2 instances |
| EBS | Persistent block storage |
| Instance Store | Temporary local storage |
| Elastic IP | Static public IPv4 address |
| ENI | Virtual network interface |
| Security Group | Stateful instance/network-interface firewall |
| Network ACL | Stateless subnet-level firewall |
| User Data | Initial instance bootstrap script |
| Instance Metadata | Information about a running instance |
| Instance Profile | Container for an IAM role |
| Auto Scaling | Automatically adjusts EC2 capacity |
| CloudWatch | Monitoring, metrics, logs, and alarms |
| EBS Snapshot | Point-in-time volume backup |
| IMDSv2 | Metadata access using session tokens |

###################################################################################################################################################
# AWS VPC, Subnet, NACL & EC2 Connectivity – Scenario-Based Interview Questions

## 31. EC2 Instance in a Public Subnet Cannot Access the Internet

**Scenario:**

An EC2 instance is launched in a public subnet. The Security Group and NACL allow outbound traffic, but the instance cannot access the internet.

**Question:** How would you troubleshoot?

**Answer:**

I would verify the following:

1. Check whether the subnet route table has a default route (`0.0.0.0/0`) pointing to an Internet Gateway (IGW).
2. Verify that the Internet Gateway is attached to the VPC.
3. Check whether the EC2 instance has a public IPv4 address or Elastic IP.
4. Verify Security Group outbound rules.
5. Verify NACL outbound and inbound rules, including ephemeral ports.
6. Check OS firewall and DNS configuration.

**Expected route table entry:**

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-xxxxxxxx
```

**Linux checks:**

```bash
ip route
ip addr
ping -c 4 8.8.8.8
curl -I https://www.google.com
```

**Key Point:** A public subnet route to an IGW does not automatically give an EC2 instance internet access. The instance also needs a public IPv4 address or Elastic IP and appropriate network permissions.

---

## 32. EC2 Instance in a Private Subnet Cannot Access the Internet

**Scenario:**

An EC2 instance in a private subnet needs to download OS packages, but internet connectivity is unavailable.

**Question:** How would you resolve this?

**Answer:**

I would verify whether the private subnet has a route to a NAT Gateway.

1. Check whether a NAT Gateway exists in a public subnet.
2. Verify that the NAT Gateway is in the Available state.
3. Verify that the NAT Gateway has an Elastic IP.
4. Ensure the public subnet route table points to an IGW.
5. Ensure the private subnet route table points to the NAT Gateway.
6. Check Security Group and NACL rules.
7. Verify DNS resolution and OS repository connectivity.

**Expected private subnet route table:**

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         nat-xxxxxxxx
```

**Expected public subnet route table:**

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-xxxxxxxx
```

**Key Point:** A NAT Gateway allows instances in private subnets to initiate outbound internet connections. It does not allow unsolicited inbound internet connections.

---

## 33. EC2 Instance Can Access the Internet but Cannot Be Accessed Through SSH

**Scenario:**

An EC2 instance can successfully download packages from the internet, but an administrator cannot connect through SSH.

**Question:** What could be the issue?

**Answer:**

Outbound internet access does not guarantee inbound SSH connectivity.

I would check:

1. Does the instance have a public IP or Elastic IP?
2. Is the Security Group allowing inbound TCP port 22 from the administrator's source IP?
3. Does the NACL allow inbound TCP 22?
4. Does the NACL allow outbound ephemeral ports for the return traffic?
5. Does the subnet route table have a route to the IGW?
6. Is SSH running inside the OS?

**Commands:**

```bash
sudo systemctl status sshd
sudo ss -tlnp | grep ':22'
sudo firewall-cmd --list-all
```

**Key Point:** NAT Gateway outbound access is not equivalent to direct inbound SSH access.

---

## 34. EC2 Instance Cannot Communicate With Another EC2 Instance in the Same VPC

**Scenario:**

Two EC2 instances are running in different subnets within the same VPC. Both instances are healthy, but they cannot communicate.

**Question:** How would you troubleshoot?

**Answer:**

I would verify:

1. Both instances belong to the expected VPC.
2. Their subnet route tables contain the VPC local route.
3. Security Groups allow the required traffic.
4. NACLs allow inbound and outbound traffic.
5. OS firewalls allow the application port.
6. The application is listening on the expected IP and port.

**Example route:**

```text
Destination       Target
10.0.0.0/16       local
```

**Test connectivity:**

```bash
ping <destination-private-ip>
nc -zv <destination-private-ip> 8080
```

**Key Point:** Different subnets in the same VPC can communicate using the VPC local route, provided network controls permit it.

---

## 35. EC2 Instances in Different VPCs Cannot Communicate

**Scenario:**

Two EC2 instances are running in different VPCs in the same AWS account. Both instances are healthy, but private IP communication is failing.

**Question:** How would you establish connectivity?

**Answer:**

I would check whether VPC Peering or Transit Gateway connectivity is configured.

For VPC Peering:

1. Create a VPC peering connection.
2. Accept the peering request.
3. Update the route table in VPC A with VPC B's CIDR pointing to the peering connection.
4. Update the route table in VPC B with VPC A's CIDR pointing to the peering connection.
5. Update Security Groups to allow the required traffic.
6. Verify NACL rules.
7. Check for overlapping VPC CIDR ranges.

**Example:**

VPC A: `10.0.0.0/16`

VPC B: `10.1.0.0/16`

VPC A route table:

```text
Destination       Target
10.1.0.0/16       pcx-xxxxxxxx
```

VPC B route table:

```text
Destination       Target
10.0.0.0/16       pcx-xxxxxxxx
```

**Key Point:** VPC Peering is not transitive. If VPC A peers with VPC B and VPC B peers with VPC C, VPC A cannot automatically communicate with VPC C through VPC B.

---

## 36. EC2 Connectivity Fails After Modifying NACL Rules

**Scenario:**

An administrator modifies the NACL rules to allow SSH traffic. However, SSH connectivity still fails.

**Question:** What could be missing?

**Answer:**

NACLs are stateless. Both inbound and outbound traffic must be explicitly allowed.

For SSH:

| Direction | Protocol | Port |
|---|---|---|
| Inbound | TCP | 22 |
| Outbound | TCP | Ephemeral ports (1024–65535) |

The exact ephemeral port range should account for the client operating system and network path.

I would verify:

1. Inbound SSH rule.
2. Outbound ephemeral port rule.
3. Rule numbers and evaluation order.
4. Explicit DENY rules.
5. Both subnet NACLs if traffic crosses multiple subnets.

**Key Point:** Security Groups are stateful, whereas NACLs are stateless.

---

## 37. EC2 Instance Can Be Accessed From One IP but Not Another

**Scenario:**

An EC2 instance accepts SSH connections from one administrator's public IP address but not from another administrator's IP.

**Question:** How would you troubleshoot?

**Answer:**

I would investigate source IP-based restrictions.

1. Check Security Group inbound rules.
2. Check NACL inbound rules.
3. Verify the actual public source IP of the second administrator.
4. Check corporate VPN, proxy, or NAT gateway source IP changes.
5. Check host-based firewall rules.
6. Review VPC Flow Logs for ACCEPT or REJECT records.

**Example Security Group rule:**

```text
Type: SSH
Protocol: TCP
Port: 22
Source: 203.0.113.10/32
```

If the second administrator uses a different public IP, the rule will not match.

**Key Point:** Always verify the actual source IP reaching AWS, not just the administrator's private workstation IP.

---

## 38. EC2 Instance Can Ping Another Instance but Application Connection Fails

**Scenario:**

Two EC2 instances can ping each other successfully, but the application running on TCP port 8080 cannot communicate.

**Question:** What would you check?

**Answer:**

Ping verifies ICMP connectivity. It does not prove TCP application connectivity.

I would check:

1. Security Group inbound TCP 8080.
2. NACL inbound and outbound rules.
3. Application service status.
4. Whether the application listens on port 8080.
5. OS firewall rules.
6. Application binding address.

**Commands:**

```bash
sudo systemctl status application
sudo ss -tlnp | grep 8080
sudo firewall-cmd --list-all
nc -zv <destination-ip> 8080
```

**Important:** If the application listens only on `127.0.0.1:8080`, remote systems cannot connect to it through the instance's network interface.

---

## 39. EC2 Instance Cannot Resolve Domain Names

**Scenario:**

An EC2 instance can ping an external IP address but cannot access websites using domain names.

**Question:** How would you troubleshoot?

**Answer:**

This indicates a possible DNS resolution issue.

I would verify:

1. VPC DNS resolution setting.
2. VPC DNS hostnames setting where applicable.
3. DHCP option set and DNS server configuration.
4. `/etc/resolv.conf`.
5. Route 53 Resolver configuration.
6. Network connectivity to the DNS resolver.
7. OS-level DNS service status.

**Commands:**

```bash
cat /etc/resolv.conf
nslookup google.com
dig google.com
getent hosts google.com
```

**Key Point:** Internet connectivity and DNS resolution are separate troubleshooting areas.

---

## 40. EC2 Instance Connectivity Fails After Moving It to Another Subnet

**Scenario:**

An EC2 instance is stopped, its primary network interface is moved to another subnet, and the instance is started. Connectivity is no longer working.

**Question:** What would you investigate?

**Answer:**

I would verify the network configuration associated with the new subnet.

1. Check the new subnet's route table association.
2. Check the new subnet's NACL.
3. Check Security Group rules.
4. Verify whether the instance has a public IP or Elastic IP.
5. Check the Availability Zone compatibility of the instance and network interface.
6. Verify the OS network configuration and application binding.

**Key Point:** A subnet change can change the instance's private IP address and public IP assignment. Also, an existing primary ENI cannot simply be moved to a different subnet; network interface and instance constraints must be considered.

---

## 41. EC2 Instance Connectivity Fails Because of an Incorrect Route Table Association

**Scenario:**

An EC2 instance is launched in a subnet that is expected to be public. However, it cannot access the internet.

**Question:** How would you identify the issue?

**Answer:**

I would verify the route table actually associated with the subnet.

1. Navigate to VPC → Subnets.
2. Select the subnet.
3. Check the Route table tab.
4. Verify whether the subnet is associated with the correct route table.
5. Check for the default route to the Internet Gateway.
6. Verify the instance has a public IP address.

**Example:**

Expected route:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-xxxxxxxx
```

**Key Point:** A route table may exist with correct entries but still not be associated with the subnet. Always verify the actual association.

---

## 42. EC2 Instance Cannot Communicate With S3 or DynamoDB

**Scenario:**

An EC2 instance in a private subnet needs to access S3 and DynamoDB, but connectivity is failing.

**Question:** How would you troubleshoot without routing traffic through a NAT Gateway?

**Answer:**

I would configure VPC Gateway Endpoints.

1. Create an S3 Gateway Endpoint.
2. Create a DynamoDB Gateway Endpoint.
3. Select the VPC.
4. Associate the endpoints with the required private subnet route tables.
5. Verify endpoint policies.
6. Check IAM permissions for the EC2 instance role.
7. Verify bucket policies and resource policies.
8. Test access from the instance.

**Example route table entry:**

```text
Destination       Target
S3 Prefix List    vpce-xxxxxxxx
```

**Key Point:** Gateway Endpoints provide private access to S3 and DynamoDB without requiring NAT Gateway or Internet Gateway connectivity.

---

## 43. EC2 Instance in a Private Subnet Cannot Connect to an On-Premises Server

**Scenario:**

An organization has an AWS VPC connected to its on-premises data center through Site-to-Site VPN. EC2 instances in the private subnet cannot communicate with on-premises servers.

**Question:** How would you troubleshoot?

**Answer:**

I would investigate connectivity on both AWS and on-premises sides.

1. Verify Site-to-Site VPN tunnel status.
2. Check AWS VPN route configuration.
3. Verify route propagation or static routes.
4. Check VPC subnet route tables.
5. Verify on-premises router routes.
6. Check Security Groups and NACLs.
7. Check on-premises firewalls.
8. Verify CIDR ranges do not overlap.
9. Use VPC Flow Logs and VPN tunnel logs for troubleshooting.

**Example AWS route table:**

```text
Destination       Target
10.100.0.0/16     vgw-xxxxxxxx
```

**Key Point:** VPN tunnel UP does not guarantee application connectivity. Routing and firewall rules must work in both directions.

---

## 44. EC2 Instance Is Unreachable After Enabling a New NACL DENY Rule

**Scenario:**

An administrator adds a DENY rule to block unwanted traffic. After the change, SSH access to several EC2 instances stops working.

**Question:** How would you identify and resolve the issue?

**Answer:**

I would inspect NACL rule numbering and evaluation order.

NACL rules are evaluated in ascending numerical order. The first matching rule is applied.

Example:

| Rule Number | Type | Port | Source | Action |
|---|---|---|---|---|
| 100 | SSH | 22 | 0.0.0.0/0 | ALLOW |
| 110 | SSH | 22 | 203.0.113.10/32 | DENY |
| * | All traffic | All | All | DENY |

Traffic from `203.0.113.10` is denied because rule 110 matches before the default rule.

**Troubleshooting:**

1. Review inbound and outbound NACL rules.
2. Check rule numbers.
3. Identify the first matching rule.
4. Review Flow Logs for REJECT traffic.
5. Correct the rule order or remove the unintended DENY rule.
6. Retest connectivity.

**Key Point:** NACLs use ordered rules. Security Groups do not use the same numbered rule evaluation model.

---

## 45. EC2 Instance Cannot Communicate Across VPCs Because of Overlapping CIDR

**Scenario:**

Two VPCs need to communicate through VPC Peering. However, AWS does not allow the peering connection because both VPCs have overlapping CIDR ranges.

**Question:** How would you resolve this?

**Answer:**

VPC Peering does not support overlapping IPv4 CIDR blocks.

Example:

```text
VPC A: 10.0.0.0/16
VPC B: 10.0.0.0/16
```

Both VPCs use the same address range.

I would:

1. Review the existing VPC CIDR allocations.
2. Plan a non-overlapping CIDR range for one VPC.
3. Migrate or recreate resources as required.
4. Establish VPC Peering or Transit Gateway connectivity.
5. Update route tables and security controls.

Example:

```text
VPC A: 10.0.0.0/16
VPC B: 10.1.0.0/16
```

**Key Point:** CIDR planning is critical in enterprise AWS architectures, especially when connecting multiple VPCs, accounts, and on-premises networks.

---

# 46. Quick Revision: Security Group vs NACL

| Feature | Security Group | NACL |
|---|---|---|
| Operating level | ENI / instance network interface | Subnet |
| Stateful | Yes | No |
| Rules | Allow rules | Allow and Deny rules |
| Rule evaluation | All applicable rules | Lowest numbered matching rule |
| Return traffic | Automatically allowed | Must be explicitly allowed |
| Association | EC2 network interfaces | Subnets |
| Default behavior | Default SG allows outbound traffic and inbound from itself | Default NACL allows all inbound and outbound |
| Custom default behavior | New SG denies inbound and allows outbound | New custom NACL denies all inbound and outbound |

# 47. Important Ports to Remember

| Service | Protocol | Port |
|---|---|---:|
| SSH | TCP | 22 |
| RDP | TCP | 3389 |
| HTTP | TCP | 80 |
| HTTPS | TCP | 443 |
| DNS | UDP/TCP | 53 |
| NFS | TCP | 2049 |
| MySQL | TCP | 3306 |
| PostgreSQL | TCP | 5432 |
| Redis | TCP | 6379 |
| Custom application | TCP | 8080 |
| Ephemeral ports | TCP/UDP | OS-dependent range |

# 48. AWS Connectivity Troubleshooting Tools

| AWS Tool | Purpose |
|---|---|
| VPC Flow Logs | Identify accepted and rejected network traffic |
| VPC Reachability Analyzer | Analyze network paths between AWS resources |
| Network Access Analyzer | Identify network access paths against security requirements |
| AWS CloudTrail | Track changes to route tables, SGs, NACLs, and other AWS resources |
| EC2 Serial Console | Troubleshoot supported instance OS and boot issues |
| Systems Manager Session Manager | Access managed instances without inbound SSH/RDP |
| CloudWatch | Monitor network metrics and alarms |

# 49. Golden Interview Troubleshooting Sequence

Whenever an EC2 connectivity issue is reported, follow this sequence:

1. Identify source IP, destination IP, protocol, and port.
2. Understand whether the connection is public, private, cross-VPC, or on-premises.
3. Verify EC2 status checks.
4. Verify subnet and route table association.
5. Verify IGW, NAT Gateway, VPC Peering, Transit Gateway, or VPN routing as applicable.
6. Check Security Group inbound and outbound rules.
7. Check NACL inbound and outbound rules, including ephemeral ports.
8. Review VPC Flow Logs.
9. Use Reachability Analyzer where applicable.
10. Check OS firewall and service listening ports.
11. Verify DNS resolution.
12. Use `tcpdump` and `nc` for packet-level troubleshooting.

**Linux commands to remember:**

```bash
ip addr
ip route
ss -tlnp
ping <destination-ip>
nc -zv <destination-ip> <port>
traceroute <destination-ip>
nslookup <hostname>
sudo tcpdump -nn -i any port <port>
sudo iptables -L -n -v
sudo firewall-cmd --list-all
```

**Final Interview Tip:** Always distinguish between a routing issue, a Security Group issue, a stateless NACL issue, an OS firewall issue, and an application-level issue. Explain how you would prove the root cause rather than simply listing AWS services.
		. We can change the IAM role on the fly when the running is in the running status.

# 50. AWS EC2 – What Happens in the Background When You Change an Instance Type?

## Interview Question

**What happens in the background when you change the instance type of an EC2 instance in AWS? Explain the complete process.**

## 1. Introduction

Changing an EC2 instance type means changing the compute capacity allocated to the instance.

For example:

- Current instance type: `t3.medium`
- New instance type: `m5.large`

This change modifies the instance's allocated resources, such as:

- vCPUs
- Memory (RAM)
- Network performance
- EBS bandwidth
- Instance family and generation

For a standard EC2 instance type change, the instance must generally be stopped before modifying its type. This is not a live CPU or RAM upgrade.

## 2. What Happens in the Background?

### Step 1: Stop the EC2 Instance

When we initiate a stop operation:

1. AWS sends a shutdown request to the EC2 instance.
2. The operating system begins its shutdown process.
3. Running applications and services are stopped.
4. The instance transitions from `running` to `stopping`.
5. The instance eventually reaches the `stopped` state.
6. The underlying compute resources are released.

**Important:** Any data stored in RAM is lost when the instance stops. Data on instance-store volumes is also lost.

### Step 2: Modify the Instance Type

Once the instance reaches the `stopped` state:

1. We select the required instance type.
2. AWS validates whether the requested instance type is supported.
3. AWS checks compatibility, including:
   - CPU architecture
   - Virtualization requirements
   - Instance configuration
   - Platform and other applicable constraints
4. AWS updates the instance configuration with the new instance type.

For example:

```text
Old instance type: t3.medium
New instance type: m5.large
```

At this stage, the instance is still stopped. The new compute capacity is not yet available until the instance starts.

### Step 3: Start the EC2 Instance

When we start the instance:

1. AWS identifies suitable underlying infrastructure.
2. AWS allocates compute resources according to the new instance type.
3. The instance receives the configured vCPU and memory capacity.
4. The operating system boots from its existing EBS root volume.
5. The operating system detects the available hardware resources.
6. System services and applications start according to their configurations.

**Note:** AWS may place the instance on different underlying physical infrastructure. However, changing the instance type does not guarantee that it will move to a different physical host.

### Step 4: Verify the Instance

After the instance starts, we should verify:

- EC2 instance state is `running`.
- System status check is passed.
- Instance status check is passed.
- SSH or RDP connectivity works.
- CPU and memory are detected correctly.
- Application services are running.
- Application connectivity is working.
- Load balancer target health is healthy, if applicable.
- CloudWatch metrics are being reported.

## 3. What Happens to Existing Resources?

| Resource | What happens after changing instance type? |
|---|---|
| EBS root volume | Remains attached and data is retained. |
| Additional EBS volumes | Generally remain attached. |
| Private IPv4 address | Normally remains the same when the instance is restarted in the same subnet. |
| Auto-assigned public IPv4 | May change after stopping and starting. |
| Elastic IP | Remains associated, subject to configuration. |
| Security groups | Remain associated. |
| Subnet | Remains the same. |
| RAM data | Lost during stop. |
| Instance-store data | Lost during stop. |
| EC2 instance ID | Remains the same. |

## 4. What Are the Risks?

### 1. Downtime

The instance becomes unavailable during the stop, modification, and start process.

### 2. Public IP Change

If the instance uses an automatically assigned public IPv4 address, it may receive a different address after restarting.

**Solution:** Use an Elastic IP where appropriate, or use a stable DNS/load-balancer endpoint.

### 3. Instance Store Data Loss

Data stored on instance-store volumes does not persist through a stop operation.

**Solution:** Back up important data to EBS, S3, or another persistent storage solution.

### 4. Instance Capacity Issues

AWS might not have sufficient capacity for the requested instance type in the selected Availability Zone.

In that case, the instance might fail to start.

**Solution:** Consider another compatible instance type or an alternative Availability Zone, subject to the architecture and migration requirements.

### 5. CPU Architecture Compatibility

For example, changing from an x86-based instance to an ARM-based instance requires a compatible operating system, applications, and dependencies.

A simple instance-type modification may not be sufficient for this architecture change.

### 6. Application Startup Failure

After restarting, applications or services may fail because of configuration, dependency, or resource-related issues.

**Solution:** Validate application and system health after the change.

## 5. AWS CLI Commands

### Step 1: Stop the Instance

```bash
aws ec2 stop-instances \
  --instance-ids i-xxxxxxxxxxxx
```

### Step 2: Check Instance State

```bash
aws ec2 describe-instances \
  --instance-ids i-xxxxxxxxxxxx
```

Wait until the instance reaches the `stopped` state.

### Step 3: Change Instance Type

```bash
aws ec2 modify-instance-attribute \
  --instance-id i-xxxxxxxxxxxx \
  --instance-type '{"Value":"m5.large"}'
```

### Step 4: Start the Instance

```bash
aws ec2 start-instances \
  --instance-ids i-xxxxxxxxxxxx
```

### Step 5: Verify Instance Status

```bash
aws ec2 describe-instance-status \
  --instance-ids i-xxxxxxxxxxxx \
  --include-all-instances
```

Check that the instance is running and both status checks are passed.

## 6. Important Interview Follow-up Questions

### Q1. Can we change the EC2 instance type without stopping the instance?

For a standard EC2 instance type modification, the instance generally needs to be stopped first.

There are specialized AWS features and workflows for changing compute capacity, but a normal instance-type modification is not a live CPU or RAM upgrade.

### Q2. Will the private IP address change?

Normally, no. The primary private IPv4 address is retained when the instance is stopped and started in the same subnet.

### Q3. Will the public IP address change?

An automatically assigned public IPv4 address may change after stopping and starting the instance.

An Elastic IP remains associated unless it is explicitly disassociated or otherwise changed.

### Q4. Will EBS data be lost?

No. EBS volumes are persistent storage and normally retain their data when an instance is stopped.

However, instance-store data is lost when the instance stops.

### Q5. What happens if AWS does not have enough capacity for the new instance type?

The instance might fail to start because the requested instance capacity is unavailable in that Availability Zone.

We can try another compatible instance type or consider another Availability Zone, depending on the architecture.

### Q6. Can we change from an Intel-based instance to an ARM-based instance?

It depends on operating system, application, and software compatibility.

For example, moving from an x86-based instance to AWS Graviton requires ARM-compatible software and dependencies. It may require application migration or rebuilding the server rather than simply changing the instance type.

### Q7. What if the EC2 instance is part of an Auto Scaling Group?

For an instance managed by an Auto Scaling Group, manually changing its type is generally not the recommended approach.

Recommended process:

1. Update the Launch Template with the new instance type.
2. Configure the desired deployment strategy.
3. Use an Auto Scaling Instance Refresh.
4. Allow Auto Scaling to replace instances gradually.
5. Verify application health behind the load balancer.

This approach helps reduce downtime.

## 7. Production Environment Best Practices

Before changing an EC2 instance type in production:

1. Inform the application and infrastructure teams.
2. Schedule a maintenance window.
3. Check application dependencies.
4. Take an EBS snapshot or verify existing backups.
5. Check whether the instance uses instance-store volumes.
6. Record the existing instance configuration.
7. Verify that the target instance type is compatible.
8. Check instance capacity in the Availability Zone.
9. Stop the instance.
10. Modify the instance type.
11. Start the instance.
12. Verify EC2 status checks.
13. Verify SSH/RDP connectivity.
14. Verify application services.
15. Check load balancer target health.
16. Monitor CloudWatch metrics and application logs.

## 8. How to Avoid Downtime?

If the application is running behind an Application Load Balancer and managed by an Auto Scaling Group, we can use a rolling replacement approach.

Example:

```text
                    Users
                      |
                      |
             Application Load Balancer
                      |
             -----------------------
             |                     |
          EC2 - Old             EC2 - Old
             |                     |
             -----------------------
                      |
             Update Launch Template
                      |
               Instance Refresh
                      |
             -----------------------
             |                     |
          EC2 - New             EC2 - New
             |                     |
             -----------------------
                      |
              Health Check
                      |
             Application Available
```

### Benefits

- Reduced application downtime.
- Gradual instance replacement.
- Better availability.
- Easier rollback planning.
- Consistent instance configuration.

The exact deployment strategy depends on the Auto Scaling Group settings, minimum healthy capacity, and application architecture.

## 9. 45-Second Interview Answer

**Question: What happens in the background when you change an EC2 instance type?**

**Answer:**

"When we change an EC2 instance type, AWS generally requires us to stop the instance first.

During the stop process, the operating system shuts down, running processes terminate, and the underlying compute resources are released.

Once the instance reaches the stopped state, we modify its instance type. AWS validates the requested configuration and updates the instance with the new type.

When we start the instance, AWS allocates compute resources according to the new instance type, and the operating system boots from the existing EBS root volume.

The EBS data is retained, and the private IP normally remains the same. However, an automatically assigned public IP may change, and instance-store data is lost.

After startup, I verify EC2 status checks, SSH or RDP connectivity, application health, load balancer target health, and CloudWatch metrics.

In production, I prefer using an Auto Scaling Group with a Launch Template update and Instance Refresh to minimize downtime."

## 10. Key Points to Remember

- EC2 instance type changes generally require stopping the instance.
- CPU and RAM are allocated according to the new instance type.
- EBS data is persistent.
- Instance-store data is lost during stop.
- Private IP normally remains unchanged.
- Auto-assigned public IP may change.
- Elastic IP remains associated.
- Instance ID remains the same.
- Capacity availability can affect startup.
- Architecture compatibility must be checked.
- Use Auto Scaling and Instance Refresh for safer production changes.

---

**Interview Tip:** Always explain the process in this order:

`Stop Instance → Modify Instance Type → Start Instance → Verify Health`

Then explain storage persistence, IP address behavior, instance-store data loss, and production downtime considerations.


# 51. Difference Between Public IP and Elastic IP (EIP)

## Introduction

In AWS, both **Public IP** and **Elastic IP (EIP)** allow an EC2 instance to communicate with the internet.

The main difference is:

- **Public IP:** Automatically assigned public IPv4 address that can change.
- **Elastic IP:** Static public IPv4 address allocated to your AWS account that remains the same until released.

## 2. Difference Between Public IP and Elastic IP

| Feature | Public IP | Elastic IP (EIP) |
|---|---|---|
| Meaning | Automatically assigned public IPv4 address | Static public IPv4 address allocated to your AWS account |
| IP stability | Can change | Remains the same until released |
| After stopping and starting EC2 | Usually changes | Remains associated |
| After reboot | Normally remains the same | Remains the same |
| Association | Automatically assigned | Can be associated or disassociated manually |
| Reassignment | AWS manages assignment | Can be moved between eligible resources |
| Cost | Public IPv4 address charges apply | Public IPv4 address charges apply |
| Best use | Temporary or ordinary internet access | Applications requiring a fixed IP |

## 3. How Public IP Works

1. Launch an EC2 instance in a subnet configured to assign a public IPv4 address.
2. AWS automatically assigns a public IP address.
3. The instance can communicate with the internet through an Internet Gateway, provided routing and security rules allow it.
4. If you stop and start the instance, the automatically assigned public IP can change.

### Example

**Before stopping:**

```text
EC2 Public IP = 13.201.10.25
```

**After stopping and starting:**

```text
EC2 Public IP = 13.201.20.45
```

The public IP changed because AWS can assign a new address after a stop/start operation.

## 4. How Elastic IP Works

1. Allocate an Elastic IP from AWS.
2. AWS reserves a static public IPv4 address for your account.
3. Associate the Elastic IP with an EC2 instance or supported network interface.
4. Even if you stop and start the EC2 instance, the Elastic IP remains associated.
5. You can disassociate it and associate it with another eligible instance or network interface.

### Example

**Before stopping:**

```text
EC2 Elastic IP = 13.201.10.25
```

**After stopping and starting:**

```text
EC2 Elastic IP = 13.201.10.25
```

The Elastic IP remains unchanged.

## 5. Real-Time Scenario

Imagine you host a website on an EC2 instance.

Your website's DNS record points to:

```text
www.example.com -> 13.201.10.25
```

### Scenario A: Using Normal Public IP

1. You stop the EC2 instance for maintenance.
2. You change the instance type.
3. You start the instance.
4. AWS may assign a different public IP.
5. Your DNS record may still point to the old IP.
6. Website connectivity can be affected until DNS is updated.

### Scenario B: Using Elastic IP

1. You stop the EC2 instance.
2. You change the instance type.
3. You start the instance.
4. The Elastic IP remains associated.
5. Your DNS record continues pointing to the same IP.

This is why Elastic IP is useful when a fixed public IPv4 address is required.

## 6. AWS CLI Commands

### Step 1: Allocate an Elastic IP

```bash
aws ec2 allocate-address --domain vpc
```

This command allocates an Elastic IP and returns details such as the allocation ID and public IP address.

### Step 2: Associate Elastic IP with an EC2 Instance

```bash
aws ec2 associate-address \
  --instance-id i-xxxxxxxxxxxx \
  --allocation-id eipalloc-xxxxxxxx
```

### Step 3: Disassociate Elastic IP

```bash
aws ec2 disassociate-address \
  --association-id eipassoc-xxxxxxxx
```

### Step 4: Release Elastic IP

```bash
aws ec2 release-address \
  --allocation-id eipalloc-xxxxxxxx
```

**Note:** Replace the example instance ID, allocation ID, and association ID with actual AWS resource IDs.

## 7. Important Interview Follow-up Questions

### Q1. Does a public IP change when we reboot an EC2 instance?

No. A normal reboot generally retains the public IP.

However, a stop and start operation can change the automatically assigned public IP.

### Q2. Does Elastic IP change when we stop and start an EC2 instance?

No. The Elastic IP remains allocated to your AWS account and associated with the instance unless you disassociate or release it.

### Q3. Can we move an Elastic IP from one EC2 instance to another?

Yes. We can disassociate the Elastic IP from the first instance and associate it with another eligible instance or network interface.

### Q4. Is Elastic IP free?

AWS charges for public IPv4 addresses, including Elastic IPs.

Check current AWS public IPv4 pricing before allocating addresses.

### Q5. Can one EC2 instance have multiple Elastic IPs?

Yes, subject to supported network interface configurations and AWS service quotas. Additional private IPv4 addresses and Elastic IP associations may be required.

### Q6. What happens to Elastic IP if we terminate the EC2 instance?

The Elastic IP is not automatically released just because the instance is terminated.

It can remain allocated to your AWS account, and applicable charges may continue.

### Q7. Can we use an Elastic IP with an Application Load Balancer?

An Application Load Balancer does not provide a directly assignable Elastic IP.

If a static IP requirement exists, consider AWS Global Accelerator or a Network Load Balancer with Elastic IP addresses, depending on the architecture.

## 8. Real-Time Production Use Case

Consider a production application running on an EC2 instance.

The application needs a fixed public IP address because an external third-party system has allowlisted that IP.

### Without Elastic IP

- EC2 gets an automatically assigned public IP.
- Instance is stopped and started.
- Public IP may change.
- Third-party allowlisting may stop working.
- Application connectivity may be interrupted.

### With Elastic IP

- Allocate a static Elastic IP.
- Associate it with the EC2 instance.
- Provide the Elastic IP to the third-party team for allowlisting.
- Stop and start the EC2 instance when required.
- The Elastic IP remains associated.

This helps maintain a consistent public IPv4 endpoint.

## 9. 30-Second Interview Answer

**Question: What is the difference between Public IP and Elastic IP in AWS?**

**Answer:**

"Public IP and Elastic IP both provide internet-facing IPv4 connectivity to an EC2 instance.

A normal public IP is automatically assigned by AWS and can change when we stop and start the instance.

An Elastic IP is a static public IPv4 address allocated to our AWS account. It remains the same even after stopping and starting the EC2 instance.

We can also move an Elastic IP from one EC2 instance to another.

For example, if we host a production website that requires a fixed IP address, we can use an Elastic IP so that the public endpoint remains unchanged during instance maintenance or replacement."

## 10. Key Points to Remember

- Public IP = Automatically assigned and potentially changeable.
- Elastic IP = Static public IPv4 address.
- Reboot = Normal public IP generally remains unchanged.
- Stop/start = Normal public IP can change.
- Elastic IP = Remains associated during stop/start.
- Elastic IP can be reassigned.
- Elastic IP is not automatically released when an EC2 instance is terminated.
- AWS charges for public IPv4 addresses.

## 11. Quick Revision

| Question | Answer |
|---|---|
| Which IP can change after stop/start? | Public IP |
| Which IP is static? | Elastic IP |
| Which IP is useful for fixed IP allowlisting? | Elastic IP |
| Can EIP be moved to another EC2 instance? | Yes |
| Does reboot normally change public IP? | No |
| Does terminating EC2 automatically release EIP? | No |

---

**Interview Tip:** Remember this simple statement:

**Public IP can change; Elastic IP is static.**

#####################################################################################
# EC2 ENI Related Questions
# AWS EC2 ENI, IP Addressing and Network Configuration – Scenario-Based Interview Questions

## 1. Important Networking Concepts

Before attending an AWS interview, understand these concepts.

| Term | Explanation |
|---|---|
| ENI | Elastic Network Interface – a virtual network card attached to an EC2 instance |
| Primary ENI | Default network interface, usually device index 0 |
| Secondary ENI | Additional network interface attached to an EC2 instance |
| Primary Private IP | Main private IPv4 address assigned to an ENI |
| Secondary Private IP | Additional private IPv4 addresses assigned to an ENI |
| Public IP | Automatically assigned public IPv4 address |
| Elastic IP | Static public IPv4 address allocated to your AWS account |
| IPv6 | IP addressing protocol that uses 128-bit addresses |
| MAC Address | Unique network interface hardware address |
| Security Group | Stateful virtual firewall associated with an ENI |
| Source/Destination Check | Setting that controls whether an instance can forward traffic not originating from or destined for itself |

## 2. How Many IP Addresses Can an EC2 Instance Have?

There is no single fixed number for all EC2 instances.

The number depends on:

1. EC2 instance type.
2. Maximum network interfaces supported.
3. Maximum private IPv4 addresses per network interface.
4. IPv6 address limits.
5. ENA queue allocation constraints on supported instance types.

### Example Configuration

Consider an illustrative EC2 configuration:

```text
EC2 Instance: Application Server

Instance Type: Example instance type

ENI 0:
    Primary Private IP:   10.0.1.10
    Secondary Private IP: 10.0.1.11
    Secondary Private IP: 10.0.1.12

ENI 1:
    Primary Private IP:   10.0.2.10
    Secondary Private IP: 10.0.2.11
```

Total:

- 2 network interfaces.
- 5 private IPv4 addresses.
- Public IPv4 addresses may be associated separately.
- IPv6 addresses may also be configured if supported by the subnet and instance type.

**Important:** This is an example configuration, not a universal EC2 limit.

### How to Check the Maximum ENI and IP Limits

AWS CLI:

```bash
aws ec2 describe-instance-types \
  --instance-types t3.medium \
  --query 'InstanceTypes[].NetworkInfo'
```

To retrieve the maximum network interfaces and IPv4 addresses per interface:

```bash
aws ec2 describe-instance-types \
  --instance-types t3.medium \
  --query 'InstanceTypes[].NetworkInfo.{
    MaximumNetworkInterfaces:MaximumNetworkInterfaces,
    IPv4AddressesPerInterface:Ipv4AddressesPerInterface,
    IPv6AddressesPerInterface:Ipv6AddressesPerInterface
  }'
```

Replace `t3.medium` with the instance type you want to investigate.

## 3. ENI (Elastic Network Interface) – Interview Questions

### Q1. What is an ENI in AWS?

**Answer:**

An Elastic Network Interface is a virtual network card attached to an EC2 instance.

It provides network connectivity and contains configuration such as:

- Private IPv4 address.
- Secondary private IPv4 addresses.
- Public IPv4 association.
- IPv6 addresses.
- Security groups.
- MAC address.
- Source/destination check setting.

### Q2. Can one EC2 instance have multiple ENIs?

**Answer:**

Yes. An EC2 instance can have multiple network interfaces depending on its instance type.

Each ENI can have its own:

- Private IP addresses.
- Security groups.
- MAC address.
- Network configuration.

### Q3. Can we detach the primary ENI from an EC2 instance?

**Answer:**

No. The primary network interface (device index 0) cannot be detached from an instance.

However, secondary network interfaces can be detached when the applicable attachment conditions are met.

### Q4. Can we attach an ENI from one EC2 instance to another?

**Answer:**

Yes.

We can detach a secondary ENI from one EC2 instance and attach it to another compatible instance.

Important conditions:

- Both instances must be in the same Availability Zone.
- The target instance must support another network interface.
- The interface must be detached before attaching it elsewhere.

The private IP addresses, MAC address, and security group configuration belong to the ENI and move with it.

### Q5. What happens if an EC2 instance fails but its secondary ENI is available?

**Answer:**

We can detach the secondary ENI from the failed instance and attach it to a replacement EC2 instance in the same Availability Zone, provided the failure and attachment conditions permit it.

This can help maintain a stable private IP address for applications.

## 4. Private IP Address – Scenario-Based Questions

### Q6. An EC2 instance has a private IP of 10.0.1.10. What happens to this IP after stopping and starting the instance?

**Answer:**

The primary private IP normally remains unchanged.

Private IPv4 addresses are associated with the network interface and persist across stop/start operations.

### Q7. Can we manually assign a private IP to an EC2 instance?

**Answer:**

Yes.

We can specify a primary private IPv4 address during instance launch or assign secondary private IPv4 addresses to its network interface.

Example:

```text
EC2 Instance:
    Primary Private IP: 10.0.1.10

    Secondary Private IP:
        10.0.1.11
        10.0.1.12
```

The addresses must belong to the IPv4 CIDR range of the selected subnet and be available.

### Q8. Can we move a secondary private IP from one EC2 instance to another?

**Answer:**

Yes.

A secondary private IPv4 address can be reassigned between network interfaces, subject to AWS restrictions.

This is useful for failover scenarios.

### Q9. Can we move the primary private IP from one ENI to another?

**Answer:**

The primary private IPv4 address of an ENI cannot simply be reassigned as a secondary address on another ENI while it remains assigned.

For an application failover design, a secondary private IP is commonly used because it can be reassigned.

### Q10. An EC2 instance has three private IP addresses. Can all three be used by applications?

**Answer:**

Yes, provided the operating system and application are configured to use them.

AWS assigning an IP to an ENI does not automatically configure every application to listen on that address.

We may need to configure the operating system, routing, and application bindings.

## 5. Public IP and Elastic IP – Scenario-Based Questions

### Q11. An EC2 instance has a private IP but no public IP. Can it access the internet?

**Answer:**

Yes, if the network is configured appropriately.

For outbound IPv4 internet access, the instance can use a NAT Gateway in a public subnet.

Example:

```text
Private EC2
    |
    |
Private Route Table
    |
    |
NAT Gateway
    |
    |
Internet Gateway
    |
    |
Internet
```

A public IP is not required on the private EC2 instance for this outbound connectivity pattern.

### Q12. An EC2 instance has a public IP, but SSH is not working. What will you check?

**Answer:**

I would check:

1. EC2 instance is running.
2. Public IP is assigned.
3. Subnet route table has a route to the Internet Gateway.
4. Internet Gateway is attached to the VPC.
5. Security Group allows inbound TCP port 22 from my source IP.
6. Network ACL allows the required inbound and outbound traffic.
7. Operating system firewall allows SSH.
8. SSH service is running.
9. Correct username and key pair are used.

### Q13. An EC2 instance has two ENIs. Can both have public IP addresses?

**Answer:**

Public IPv4 addresses can be associated with network interfaces, subject to AWS configuration and service limits.

An Elastic IP can be associated with a private IPv4 address on an ENI.

However, automatic public IPv4 assignment at launch has specific restrictions. For example, you cannot use the auto-assign public IP option when specifying multiple network interfaces during launch.

### Q14. What happens to the public IP after stopping and starting EC2?

**Answer:**

An automatically assigned public IPv4 address is released when an instance is stopped and a new address is normally assigned when it starts again.

An Elastic IP remains associated unless it is explicitly disassociated or released.

### Q15. Can one EC2 instance have multiple Elastic IP addresses?

**Answer:**

Yes, subject to supported ENI configuration and AWS quotas.

Each Elastic IP is associated with a private IPv4 address on a network interface.

### Q16. If an EC2 instance is terminated, will its Elastic IP be deleted automatically?

**Answer:**

No. An Elastic IP can remain allocated to the AWS account after the instance is terminated.

We should release unused Elastic IPs to avoid unnecessary charges.

## 6. Multiple ENI – Real-Time Scenarios

### Q17. You have one EC2 instance with two ENIs. Why would you use two network interfaces?

**Answer:**

Some common use cases are:

1. Separate management and application traffic.
2. Separate internal and external network connectivity.
3. Network appliances such as firewalls.
4. Applications requiring different security group configurations.
5. Specialized routing and network isolation requirements.

Example:

```text
                  EC2 Instance
                       |
             ---------------------
             |                   |
          ENI 0                ENI 1
             |                   |
        Application          Management
          Network              Network
             |                   |
       10.0.1.10             10.0.2.10
```

### Q18. Can two ENIs attached to the same EC2 instance belong to different subnets?

**Answer:**

Yes, provided both subnets belong to the same Availability Zone and the instance type supports multiple ENIs.

Each ENI belongs to a specific subnet.

### Q19. Can we attach an ENI from Availability Zone A to an EC2 instance in Availability Zone B?

**Answer:**

No.

An ENI can only be attached to an EC2 instance in the same Availability Zone.

### Q20. An EC2 instance has two ENIs. One is working, but the other is not communicating. What will you troubleshoot?

**Answer:**

I would check:

1. Whether the second ENI is attached.
2. Whether its status is correct.
3. Private IP address assignment.
4. Security group rules associated with the second ENI.
5. Subnet route table.
6. Network ACL.
7. Operating system network interface configuration.
8. Route table inside the operating system.
9. Source/destination check if traffic forwarding is required.

## 7. Secondary IP Address – Scenario-Based Questions

### Q21. Why do we assign multiple private IP addresses to one EC2 instance?

**Answer:**

Some common use cases:

- Hosting multiple websites.
- Running multiple network services.
- Network appliance configurations.
- Failover using a movable secondary IP.
- Applications that need different IP bindings.

### Q22. An EC2 instance has a secondary private IP of 10.0.1.20. The server fails. How can you maintain the same IP on another server?

**Answer:**

A possible failover process:

1. Launch or identify a replacement EC2 instance.
2. Ensure it is in the same Availability Zone.
3. Make the secondary private IP available for reassignment.
4. Assign that IP to the replacement instance's ENI.
5. Configure the operating system and application.
6. Verify connectivity.

This can help maintain a stable private endpoint.

### Q23. Can we assign a secondary IP while an EC2 instance is running?

**Answer:**

Yes. Secondary private IPv4 addresses can be assigned to or unassigned from an ENI attached to a running instance, subject to supported configurations.

The operating system may also need network configuration changes.

## 8. Security Group and Network Interface Scenarios

### Q24. Are Security Groups attached to an IP address or an ENI?

**Answer:**

Security Groups are associated with network interfaces, not individual IP addresses.

Therefore, multiple IP addresses on the same ENI are subject to that ENI's security group rules.

### Q25. An EC2 instance has two ENIs with different Security Groups. How does traffic work?

**Answer:**

Each ENI is evaluated using its associated Security Groups.

Example:

```text
ENI 0:
    Private IP: 10.0.1.10
    Security Group: SG-Web

ENI 1:
    Private IP: 10.0.2.10
    Security Group: SG-Management
```

Traffic entering through ENI 0 is evaluated against SG-Web.

Traffic entering through ENI 1 is evaluated against SG-Management.

### Q26. What is the difference between Security Group and NACL?

**Answer:**

| Feature | Security Group | Network ACL |
|---|---|---|
| Level | ENI | Subnet |
| Type | Stateful | Stateless |
| Rules | Allow rules | Allow and deny rules |
| Return traffic | Automatically allowed for tracked connections | Must be explicitly allowed |
| Rule evaluation | All applicable rules are considered | Rules evaluated in order |

### Q27. What happens if Security Group allows SSH but NACL blocks SSH?

**Answer:**

SSH connectivity will fail because both the Security Group and NACL must allow the required traffic.

## 9. Source/Destination Check – Important Interview Questions

### Q28. What is Source/Destination Check in EC2?

**Answer:**

By default, EC2 instances perform source/destination checking.

This means the instance should send or receive traffic only when it is the source or destination of that traffic.

If the instance acts as a router, NAT device, or firewall, this check may need to be disabled.

### Q29. You configure an EC2 instance as a NAT appliance, but traffic forwarding is not working. What will you check?

**Answer:**

I would check:

1. Disable source/destination check on the NAT instance's ENI.
2. Enable IP forwarding in the operating system.
3. Configure appropriate routes.
4. Configure NAT rules.
5. Check Security Groups.
6. Check NACL rules.
7. Verify return traffic routing.

### Q30. Is source/destination check disabled by default?

**Answer:**

No. It is enabled by default.

For network appliances that forward traffic, it may need to be disabled.

## 10. IPv6 – Interview Questions

### Q31. Can an EC2 instance have both IPv4 and IPv6 addresses?

**Answer:**

Yes.

An EC2 instance can operate in a dual-stack VPC and subnet, where it has IPv4 and IPv6 addressing.

### Q32. Can IPv6 addresses be reassigned from one ENI to another?

**Answer:**

An IPv6 address cannot be reassigned directly while it is assigned to another ENI.

First unassign it from the original ENI, then assign it to the destination ENI if supported.

### Q33. Does IPv6 require an Internet Gateway?

**Answer:**

For internet-routable IPv6 connectivity through a VPC, an appropriate route to an Internet Gateway is commonly used.

Unlike IPv4 public IP addressing, IPv6 addresses are not translated through the standard IPv4 public/private NAT mapping.

Security Groups and NACLs must also allow the required traffic.

## 11. AWS CLI Commands – Practical Commands

### 1. List Network Interfaces

```bash
aws ec2 describe-network-interfaces
```

### 2. Get ENI Details for an Instance

```bash
aws ec2 describe-network-interfaces \
  --filters Name=attachment.instance-id,Values=i-xxxxxxxxxxxx
```

### 3. Create a Network Interface

```bash
aws ec2 create-network-interface \
  --subnet-id subnet-xxxxxxxx \
  --description "Application Secondary ENI"
```

### 4. Attach a Network Interface

```bash
aws ec2 attach-network-interface \
  --network-interface-id eni-xxxxxxxx \
  --instance-id i-xxxxxxxxxxxx \
  --device-index 1
```

### 5. Detach a Network Interface

```bash
aws ec2 detach-network-interface \
  --attachment-id eni-attach-xxxxxxxx
```

### 6. Assign a Secondary Private IP

```bash
aws ec2 assign-private-ip-addresses \
  --network-interface-id eni-xxxxxxxx \
  --private-ip-addresses 10.0.1.20
```

### 7. Unassign a Secondary Private IP

```bash
aws ec2 unassign-private-ip-addresses \
  --network-interface-id eni-xxxxxxxx \
  --private-ip-addresses 10.0.1.20
```

### 8. Disable Source/Destination Check

```bash
aws ec2 modify-network-interface-attribute \
  --network-interface-id eni-xxxxxxxx \
  --no-source-dest-check
```

### 9. Check Instance Type Network Limits

```bash
aws ec2 describe-instance-types \
  --instance-types t3.medium \
  --query 'InstanceTypes[].NetworkInfo'
```

### 10. Check EC2 Instance IP Information

```bash
aws ec2 describe-instances \
  --instance-ids i-xxxxxxxxxxxx \
  --query 'Reservations[].Instances[].{
    InstanceId:InstanceId,
    PrivateIP:PrivateIpAddress,
    PublicIP:PublicIpAddress,
    NetworkInterfaces:NetworkInterfaces
  }'
```

## 12. Troubleshooting Scenarios

### Scenario 1: EC2 has a private IP but cannot access the internet.

**Possible causes:**

- No NAT Gateway or NAT instance for private subnet outbound IPv4 access.
- Incorrect route table.
- NAT Gateway is unavailable.
- Security Group outbound rules block traffic.
- NACL blocks traffic.
- DNS configuration issue.

### Scenario 2: EC2 has a public IP but cannot access the internet.

**Possible causes:**

- Internet Gateway not attached.
- Route table missing `0.0.0.0/0` to the Internet Gateway.
- Security Group outbound restrictions.
- NACL restrictions.
- Operating system firewall.
- Incorrect DNS settings.

### Scenario 3: EC2 has multiple IPs, but an application listens only on one IP.

**Possible causes:**

- Application is bound to a specific IP.
- Operating system interface configuration is incomplete.
- Application configuration does not include the secondary IP.

**Solution:**

Verify the application listening address and operating system network configuration.

Linux:

```bash
ip addr show
```

```bash
ss -tulnp
```

Windows:

```powershell
ipconfig /all
```

```powershell
netstat -ano
```

### Scenario 4: You attached a second ENI, but traffic is going through the wrong interface.

**Possible causes:**

- Incorrect route table inside the operating system.
- Default gateway configuration.
- Policy-based routing requirements.
- Asymmetric routing.

**Solution:**

Check routing configuration and source-based routing requirements.

Linux:

```bash
ip route
```

```bash
ip rule
```

### Scenario 5: An EC2 instance cannot communicate with another EC2 instance in the same VPC.

**Troubleshooting:**

1. Verify private IP addresses.
2. Check Security Groups.
3. Check NACLs.
4. Check subnet route tables.
5. Check VPC CIDR overlap.
6. Check operating system firewall.
7. Check application listening ports.
8. Review VPC Flow Logs.

## 13. Real-Time Architecture Scenarios

### Scenario A: Separate Application and Management Traffic

**Requirement:** Application traffic and administrator access must use separate network interfaces.

```text
                  EC2 Application Server
                           |
                 ---------------------
                 |                   |
               ENI 0               ENI 1
                 |                   |
          Application Network   Management Network
                 |                   |
           10.0.1.10             10.0.2.10
```

**Interview Answer:**

I would configure two ENIs in suitable subnets in the same Availability Zone.

I would apply separate Security Groups and configure operating system routing carefully to prevent asymmetric routing.

### Scenario B: Application Failover Using Secondary IP

**Requirement:** If the primary application server fails, another server should take over the same private IP.

```text
              Application Clients
                       |
                       |
                10.0.1.50
                       |
                Secondary IP
                       |
                ----------------
                |              |
             Server A       Server B
              Active         Standby
```

**Interview Answer:**

I would configure a secondary private IPv4 address and design a failover process to reassign it to the standby instance.

The failover process must also handle application health, ENI configuration, and routing.

### Scenario C: NAT Instance

**Requirement:** Private EC2 instances need outbound internet connectivity.

```text
Private EC2
     |
     |
Private Route Table
     |
     |
NAT Instance
     |
     |
Internet Gateway
     |
     |
Internet
```

**Interview Answer:**

I would configure the NAT instance with appropriate routing, IP forwarding, and NAT rules.

I would disable source/destination checking on its network interface and verify the security rules.

For most production environments, I would evaluate AWS NAT Gateway as the managed alternative.

## 14. Important Numbers and Configuration Rules

| Question | Correct understanding |
|---|---|
| Maximum ENIs per EC2? | Depends on instance type |
| Maximum private IPv4 addresses per ENI? | Depends on instance type |
| Maximum IPv6 addresses per ENI? | Depends on instance type |
| Can primary ENI be detached? | No |
| Can secondary ENI be detached? | Yes, subject to conditions |
| Can ENI move between AZs? | No |
| Can secondary private IPv4 be reassigned? | Yes |
| Can private IPv4 remain after stop/start? | Yes |
| Are Security Groups attached to individual IPs? | No, they are associated with ENIs |
| Can an ENI have multiple private IPs? | Yes |
| Can an ENI have multiple IPv6 addresses? | Yes, subject to limits |
| Can a secondary ENI have a different Security Group? | Yes |
| Is source/destination check enabled by default? | Yes |

## 15. 60-Second Interview Answer

**Question: Explain ENI and how many IP addresses an EC2 instance can have.**

**Answer:**

"An ENI, or Elastic Network Interface, is a virtual network card attached to an EC2 instance.

Every EC2 instance has a primary network interface, and depending on the instance type, we can attach additional secondary network interfaces.

Each ENI can have a primary private IP address and multiple secondary private IP addresses. We can also configure public IPv4 addresses, Elastic IP associations, IPv6 addresses, and Security Groups.

The maximum number of ENIs and IP addresses depends on the EC2 instance type.

In real-time environments, we use multiple ENIs to separate application and management traffic, configure network appliances, or support specific network architectures.

For high availability, we can also reassign a secondary private IP address or move a secondary ENI to a replacement instance in the same Availability Zone.

I would always verify the instance type network limits, Security Groups, route tables, NACLs, and operating system routing before implementing such configurations."

## 16. Quick Revision – Must Remember

1. ENI = Virtual network card.
2. Every EC2 instance has a primary ENI.
3. Primary ENI cannot be detached.
4. Secondary ENIs can be detached and attached to other instances subject to conditions.
5. ENI attachment must be within the same Availability Zone.
6. One ENI can have multiple private IPv4 addresses.
7. Secondary private IPv4 addresses can be reassigned.
8. Security Groups are attached to ENIs.
9. Source/destination check is enabled by default.
10. NAT instances generally require source/destination check to be disabled.
11. Private IPv4 addresses persist through stop/start.
12. Automatic public IPv4 addresses can change after stop/start.
13. Elastic IPs are static public IPv4 addresses.
14. Maximum ENI and IP counts depend on instance type.
15. Always check route tables, Security Groups, NACLs, and OS routing during troubleshooting.


**Interview Preparation Tip:** Focus especially on ENI, primary and secondary private IPs, multiple ENIs, Elastic IP association, source/destination check, Security Groups, and troubleshooting. These concepts are frequently connected in real-world AWS infrastructure scenarios.

##############
# EBS Related
# AWS EBS and EBS Snapshots – Scenario-Based Interview Questions and Answers

## 1. Important EBS Concepts

| Term | Explanation |
|---|---|
| EBS | Elastic Block Store – persistent block storage for EC2 |
| EBS Volume | Virtual disk that can be attached to an EC2 instance |
| Root Volume | Volume containing the operating system |
| Data Volume | Additional volume used for application data |
| Snapshot | Point-in-time backup of an EBS volume |
| gp3 | General-purpose SSD volume |
| gp2 | Previous-generation general-purpose SSD volume |
| io2 | Provisioned IOPS SSD volume |
| st1 | Throughput-optimized HDD |
| sc1 | Cold HDD |
| IOPS | Input/output operations per second |
| Throughput | Amount of data transferred per second |
| Multi-Attach | Allows supported io1/io2 volumes to attach to multiple instances in the same AZ |
| Fast Snapshot Restore | Helps volumes created from snapshots achieve full provisioned performance immediately |

## 2. EBS Volume – Scenario-Based Interview Questions

### Q1. Your EC2 instance is running out of disk space. How will you increase the EBS volume size?

**Answer:**

I would follow these steps:

1. Open the AWS EC2 console.
2. Navigate to Volumes under Elastic Block Store.
3. Select the required EBS volume.
4. Choose Modify Volume.
5. Increase the volume size.
6. Wait for the modification to complete.
7. Log in to the EC2 instance.
8. Extend the partition and filesystem.
9. Verify the new disk size.

**Example:**

```text
Before:
EBS Volume = 50 GiB

After:
EBS Volume = 100 GiB
```

Linux commands:

```bash
lsblk
df -h
```

For a typical Linux partition:

```bash
sudo growpart /dev/nvme0n1 1
```

For an ext4 filesystem:

```bash
sudo resize2fs /dev/nvme0n1p1
```

For an XFS filesystem:

```bash
sudo xfs_growfs /
```

**Important:** Device names and partition numbers depend on the operating system and disk configuration. Check them before executing commands.

EBS supports increasing volume size without detaching the volume in supported configurations. However, increasing the AWS volume size alone does not automatically extend the filesystem.

### Q2. You increased an EBS volume from 50 GiB to 100 GiB, but Linux still shows 50 GiB. What will you do?

**Answer:**

This happens because AWS has increased the block device size, but the partition or filesystem has not been extended.

I would check:

```bash
lsblk
df -h
```

Then extend the partition:

```bash
sudo growpart /dev/nvme0n1 1
```

Extend the filesystem according to its type.

For ext4:

```bash
sudo resize2fs /dev/nvme0n1p1
```

For XFS:

```bash
sudo xfs_growfs /
```

Finally:

```bash
df -h
```

### Q3. Can we reduce an EBS volume size from 100 GiB to 50 GiB?

**Answer:**

No. EBS does not support directly reducing the size of an existing volume.

Possible approach:

1. Take a snapshot of the existing volume.
2. Create a new smaller EBS volume, if the amount of data fits.
3. Attach the new volume to an EC2 instance.
4. Create the required filesystem.
5. Copy the data.
6. Verify the data.
7. Update application mount points.
8. Replace the old volume after validation.

### Q4. Can we detach an EBS volume from a running EC2 instance?

**Answer:**

Yes, a non-root EBS data volume can generally be detached from a running instance.

Before detaching:

1. Stop application writes.
2. Unmount the filesystem.
3. Flush pending writes.
4. Detach the volume from AWS.

Example Linux commands:

```bash
sudo sync
sudo umount /data
```

Then detach the volume through the AWS console or CLI.

**Important:** For root volumes, the instance generally needs to be stopped before detaching.

### Q5. An EC2 instance is terminated. Will the attached EBS volumes be deleted?

**Answer:**

It depends on the `DeleteOnTermination` setting.

Typical defaults:

- Root volume: commonly `true`.
- Additional data volumes: commonly `false`.

However, the actual setting must be verified.

If `DeleteOnTermination` is false, the EBS volume can remain after EC2 termination.

This is useful when application data must be retained independently of the instance.

### Q6. Your EC2 instance is not responding, but you need its data. What will you do?

**Answer:**

I would:

1. Identify the affected EBS volume.
2. Check whether the volume is healthy and available for recovery.
3. Take a snapshot if appropriate.
4. Create a new EBS volume from the snapshot.
5. Ensure the new volume is in the same AZ as the recovery instance.
6. Attach it to a recovery EC2 instance.
7. Mount the filesystem.
8. Verify and recover the data.

This approach helps recover data without relying on the original EC2 operating system.

### Q7. Can an EBS volume be attached to an EC2 instance in another Availability Zone?

**Answer:**

Normally, no. Standard EBS volumes are AZ-specific.

For example:

```text
Volume: us-east-1a
EC2:    us-east-1b
```

This volume cannot be directly attached to that instance.

**Solution:**

1. Take a snapshot of the volume.
2. Create a new volume from that snapshot.
3. Select the required Availability Zone.
4. Attach the new volume to the target EC2 instance.

### Q8. Your EC2 instance has two EBS volumes. How will you identify which volume is consuming more space?

**Answer:**

Linux commands:

```bash
lsblk
df -h
du -sh /var/*
```

To identify large files:

```bash
sudo du -ah /var | sort -rh | head -20
```

I would also check CloudWatch volume metrics and application logs.

**Important:** EBS volume utilization and filesystem utilization are different measurements.

## 3. EBS Volume Performance – Scenario-Based Questions

### Q9. Your application is slow because disk I/O is high. How will you troubleshoot?

**Answer:**

I would check:

1. EBS volume type.
2. Provisioned IOPS.
3. Throughput configuration.
4. Volume queue length.
5. Read/write latency.
6. EC2 instance EBS bandwidth limits.
7. Application disk activity.

Linux commands:

```bash
iostat -xz 5
```

```bash
iotop
```

```bash
df -h
```

CloudWatch metrics to monitor:

- VolumeReadOps
- VolumeWriteOps
- VolumeReadBytes
- VolumeWriteBytes
- VolumeQueueLength
- VolumeReadLatency
- VolumeWriteLatency
- BurstBalance, where applicable

**Solution:**

Depending on the bottleneck, I would consider moving from gp2 to gp3, increasing IOPS or throughput, or using io2 for workloads requiring higher sustained I/O performance.

### Q10. What is the difference between gp2 and gp3?

**Answer:**

Both are general-purpose SSD EBS volume types.

| Feature | gp2 | gp3 |
|---|---|---|
| Performance model | Performance tied to volume size and burst credits | IOPS and throughput configurable independently of volume size |
| Baseline IOPS | Depends on volume size | Baseline included with the volume |
| Additional IOPS | Depends on volume size and burst behavior | Can be provisioned separately |
| Cost optimization | Older general-purpose option | Often more cost-effective |
| Recommended use | Existing workloads | Many general-purpose workloads |

### Q11. Your EBS volume shows low BurstBalance. What does this mean?

**Answer:**

BurstBalance is relevant to burst-credit-based EBS performance, such as gp2 and certain HDD volumes.

A low balance means the volume has consumed much of its available burst capacity.

This may affect performance.

Possible solutions:

- Increase volume size where appropriate.
- Move from gp2 to gp3.
- Select a suitable provisioned IOPS volume.
- Review the workload's I/O pattern.

### Q12. What is the difference between IOPS and throughput?

**Answer:**

- IOPS measures the number of input/output operations performed per second.
- Throughput measures the amount of data transferred per second.

Example:

```text
IOPS:
10,000 operations per second

Throughput:
500 MiB per second
```

A database workload may require high IOPS, while a large sequential file-processing workload may require high throughput.

### Q13. Your database requires consistently high disk performance. Which EBS volume would you select?

**Answer:**

I would evaluate io2 Provisioned IOPS SSD for a database that requires consistently high IOPS and low latency.

I would consider:

- Required IOPS.
- Throughput.
- Latency.
- Durability requirements.
- EC2 instance EBS bandwidth.
- Cost.

The final selection depends on actual workload performance requirements.

## 4. EBS Snapshot – Scenario-Based Interview Questions

### Q14. What is an EBS snapshot?

**Answer:**

An EBS snapshot is a point-in-time backup of an EBS volume.

It is useful for:

- Data backup.
- Disaster recovery.
- Restoring deleted data.
- Creating new volumes.
- Migrating data across Availability Zones.
- Copying data across AWS Regions.

Snapshots are stored in AWS-managed infrastructure backed by Amazon S3. They cannot be accessed as ordinary customer S3 objects through the S3 console.

### Q15. You have a 100 GiB EBS volume. You take a snapshot. Then you modify 20 GiB of data and take another snapshot. How does AWS store the snapshots?

**Answer:**

EBS snapshots are incremental.

Example:

```text
Volume Size = 100 GiB

First Snapshot:
    Initial snapshot

Modify 20 GiB of data

Second Snapshot:
    Stores changed blocks since the previous snapshot
```

The first snapshot captures the initial volume data. The next snapshot stores only changed and newly written blocks.

This avoids storing duplicate blocks unnecessarily.

### Q16. If we delete the first snapshot, will the second snapshot become unusable?

**Answer:**

No.

AWS manages snapshot dependencies.

Deleting an earlier snapshot does not make a later active snapshot unusable. AWS preserves the blocks required by the remaining snapshots.

Also, deleting one snapshot does not necessarily reduce snapshot storage costs immediately.

### Q17. Can we take an EBS snapshot while the EC2 instance is running?

**Answer:**

Yes.

AWS allows snapshot creation while an EBS volume is attached to a running EC2 instance.

However, snapshot creation is asynchronous.

For better consistency:

1. Pause application writes where possible.
2. Flush pending writes.
3. For databases, use database-aware backup or quiescing procedures.
4. Create the snapshot.
5. Resume normal writes once the snapshot has entered the pending state, if following the recommended quiescing workflow.

For root volumes, AWS recommends stopping the instance before creating the snapshot when possible.

### Q18. Your application is a database server. Can you directly take a snapshot without stopping the application?

**Answer:**

A snapshot can be created while the database is running, but it may only be crash-consistent rather than application-consistent.

I would prefer:

1. Use database-native backup tools or supported quiescing procedures.
2. Flush database writes.
3. Create the snapshot.
4. Resume normal application activity.

For applications using multiple EBS volumes, I would consider multi-volume snapshots to capture the volumes together.

### Q19. Can we create an EBS volume from a snapshot?

**Answer:**

Yes.

Steps:

1. Navigate to EC2 Snapshots.
2. Select the required snapshot.
3. Choose Create Volume from Snapshot.
4. Select the required volume type.
5. Select the volume size.
6. Select the target Availability Zone.
7. Create the volume.
8. Attach it to the EC2 instance.
9. Mount and verify the filesystem.

The new volume initially represents the data captured in the snapshot.

### Q20. Your production EC2 instance has corrupted data. How will you restore it using a snapshot?

**Answer:**

I would:

1. Identify the most recent known-good snapshot.
2. Verify the snapshot status is completed.
3. Create a new EBS volume from that snapshot.
4. Select the same Availability Zone as the recovery instance.
5. Attach the volume to a recovery instance.
6. Mount the filesystem.
7. Verify the recovered files.
8. Replace or restore the production data.
9. Validate the application.

If the root volume is corrupted, I can create a replacement root volume from a suitable snapshot and use an appropriate root-volume recovery procedure.

### Q21. Can we restore an EBS snapshot into another Availability Zone?

**Answer:**

Yes.

A snapshot can be used to create a new EBS volume in another Availability Zone within the same Region.

Example:

```text
Original Volume:
us-east-1a

Snapshot:
us-east-1

New Volume:
us-east-1b
```

This is useful for Availability Zone migration and recovery.

### Q22. Can we copy an EBS snapshot to another AWS Region?

**Answer:**

Yes.

Snapshot copying across Regions is supported.

Use cases:

- Disaster recovery.
- Geographic backup.
- Regional migration.
- Business continuity.

After copying the snapshot to the destination Region, create a new EBS volume in the required Availability Zone.

### Q23. Can we share an EBS snapshot with another AWS account?

**Answer:**

Yes.

We can modify snapshot permissions to share a snapshot with another AWS account.

For encrypted snapshots, we must also ensure that the receiving account has the necessary permissions to use the associated KMS key.

The receiving account can copy the shared snapshot and create a volume from its own copy, subject to encryption and permission requirements.

### Q24. What happens if an EBS snapshot is still in pending state?

**Answer:**

It means the snapshot creation process is still in progress.

AWS creates the snapshot asynchronously and transfers the required data.

We can monitor its status:

```bash
aws ec2 describe-snapshots \
  --snapshot-ids snap-xxxxxxxx
```

Possible statuses include:

- pending
- completed
- error

For recovery operations, I would normally wait until the snapshot reaches `completed`.

## 5. EBS Encryption – Scenario-Based Questions

### Q25. Your EBS volume is unencrypted. Can you convert it into an encrypted volume?

**Answer:**

Yes, but we generally use a snapshot-and-copy workflow.

Steps:

1. Create a snapshot of the unencrypted volume.
2. Copy the snapshot and enable encryption.
3. Select the required AWS KMS key.
4. Wait for the encrypted snapshot copy to complete.
5. Create a new EBS volume from the encrypted snapshot.
6. Attach the new volume to the EC2 instance.
7. Verify application and data access.

### Q26. If you create a snapshot from an encrypted EBS volume, will the snapshot also be encrypted?

**Answer:**

Yes.

A snapshot created from an encrypted volume is automatically encrypted using the same KMS key as the source volume.

### Q27. Can we create an encrypted EBS volume from an unencrypted snapshot?

**Answer:**

Yes.

We can create an encrypted copy of the unencrypted snapshot and then create an encrypted EBS volume from that copy.

### Q28. Your encrypted EBS volume is not accessible after moving it to another AWS account. What could be the reason?

**Answer:**

A possible reason is that the receiving account does not have permission to use the KMS key.

I would check:

1. Snapshot sharing permissions.
2. KMS key policy.
3. IAM permissions.
4. Whether the snapshot is encrypted with a customer-managed key.
5. Whether the receiving account has copied the shared snapshot using an accessible KMS key.

## 6. Disaster Recovery and Backup Scenarios

### Q29. Your company wants daily EBS backups. How will you automate them?

**Answer:**

I would use Amazon Data Lifecycle Manager (DLM) or AWS Backup.

Example backup policy:

```text
Backup Schedule:
    Daily

Retention:
    7 days

Weekly:
    4 weeks

Monthly:
    12 months
```

The exact retention policy depends on business requirements.

Benefits:

- Automated snapshot creation.
- Retention management.
- Reduced manual work.
- Consistent backup policies.
- Better recovery planning.

### Q30. Your company wants disaster recovery in another AWS Region. What will you do?

**Answer:**

I would design a cross-Region backup strategy.

Steps:

1. Create regular EBS snapshots.
2. Copy snapshots to the DR Region.
3. Ensure encryption and KMS permissions are configured.
4. Define the target EC2 instance configuration.
5. During disaster recovery, create EBS volumes from the copied snapshots.
6. Launch or recover EC2 instances.
7. Attach and mount volumes.
8. Validate application services.
9. Redirect traffic using the DR networking and DNS strategy.

### Q31. How will you recover from accidental deletion of an EBS snapshot?

**Answer:**

I would first check whether the snapshot is protected by:

- EBS Snapshot Recycle Bin.
- Snapshot Lock.
- A separate retained backup copy.
- AWS Backup recovery points.

If the snapshot is protected by Recycle Bin and still within its retention period, it may be recoverable.

If no retained copy or protection exists, the deleted snapshot may not be recoverable.

### Q32. Your company needs to retain snapshots for several years. How can you reduce costs?

**Answer:**

I would consider:

1. EBS Snapshot Archive for snapshots that are rarely accessed and suitable for long-term retention.
2. Retention policies through DLM or AWS Backup.
3. Removal of unnecessary recovery points.
4. Reviewing snapshot storage usage.
5. Using appropriate backup retention based on compliance requirements.

Archived snapshots require restoration to the standard tier before creating an EBS volume.

## 7. Real-Time Production Scenarios

### Scenario A: Production Server Disk Is Full

**Requirement:**

An application server has a 50 GiB EBS volume. The filesystem is 95% full.

**Solution:**

1. Check disk usage using `df -h`.
2. Identify large files and directories.
3. Review application logs.
4. Check whether disk expansion is required.
5. Modify the EBS volume from 50 GiB to 100 GiB.
6. Extend the partition.
7. Extend the filesystem.
8. Verify the new size.
9. Monitor disk utilization.

### Scenario B: EC2 Instance Terminated Accidentally

**Requirement:**

An EC2 instance was terminated, and the team needs its application data.

**Solution:**

1. Check whether the data volume still exists.
2. If the volume was deleted, identify the latest available snapshot.
3. Create a new EBS volume from the snapshot.
4. Launch a recovery instance in the same AZ.
5. Attach the restored volume.
6. Mount the filesystem.
7. Verify application data.
8. Recover the application.

### Scenario C: Application Database Is Corrupted

**Requirement:**

The production database files are corrupted, and the team wants to restore the previous state.

**Solution:**

1. Stop or isolate the affected application as appropriate.
2. Identify the latest valid application-consistent backup.
3. Restore the database using native database recovery procedures.
4. If using EBS snapshots, create replacement volumes from the appropriate snapshots.
5. Attach and mount the volumes.
6. Verify database integrity.
7. Start the database.
8. Validate application connectivity.

### Scenario D: Move an Application Server to Another Availability Zone

**Requirement:**

The application server is running in AZ-A, but the company wants to move it to AZ-B.

**Solution:**

1. Take snapshots of the required EBS volumes.
2. Create new EBS volumes from those snapshots in AZ-B.
3. Launch or prepare an EC2 instance in AZ-B.
4. Attach the new volumes.
5. Configure mount points.
6. Validate the application.
7. Update traffic routing.

### Scenario E: Improve Database Disk Performance

**Requirement:**

The database application is experiencing high disk latency.

**Solution:**

1. Review EBS volume metrics.
2. Check IOPS and throughput.
3. Check EC2 instance EBS bandwidth limits.
4. Identify whether the workload is random or sequential.
5. Evaluate gp3 or io2.
6. Modify the volume configuration as appropriate.
7. Monitor latency after the change.

## 8. Important AWS CLI Commands

### 1. List EBS Volumes

```bash
aws ec2 describe-volumes
```

### 2. Create an EBS Volume

```bash
aws ec2 create-volume \
  --availability-zone us-east-1a \
  --size 100 \
  --volume-type gp3
```

### 3. Attach an EBS Volume

```bash
aws ec2 attach-volume \
  --volume-id vol-xxxxxxxx \
  --instance-id i-xxxxxxxxxxxx \
  --device /dev/sdf
```

### 4. Detach an EBS Volume

```bash
aws ec2 detach-volume \
  --volume-id vol-xxxxxxxx
```

### 5. Modify EBS Volume Size

```bash
aws ec2 modify-volume \
  --volume-id vol-xxxxxxxx \
  --size 200
```

### 6. Check Volume Modification Status

```bash
aws ec2 describe-volumes-modifications \
  --volume-ids vol-xxxxxxxx
```

### 7. Create a Snapshot

```bash
aws ec2 create-snapshot \
  --volume-id vol-xxxxxxxx \
  --description "Production volume backup"
```

### 8. List Snapshots

```bash
aws ec2 describe-snapshots \
  --owner-ids self
```

### 9. Create a Volume from a Snapshot

```bash
aws ec2 create-volume \
  --snapshot-id snap-xxxxxxxx \
  --availability-zone us-east-1a \
  --volume-type gp3
```

### 10. Copy Snapshot to Another Region

Run this command using the destination Region:

```bash
aws ec2 copy-snapshot \
  --source-region us-east-1 \
  --source-snapshot-id snap-xxxxxxxx \
  --description "DR Region Snapshot"
```

### 11. Delete a Snapshot

```bash
aws ec2 delete-snapshot \
  --snapshot-id snap-xxxxxxxx
```

**Important:** Verify the volume, snapshot, Region, and Availability Zone before executing production commands.

## 9. Important Differences – EBS Volume vs Snapshot

| Feature | EBS Volume | EBS Snapshot |
|---|---|---|
| Purpose | Active block storage | Point-in-time backup |
| Attachment | Can attach to EC2 | Cannot attach directly |
| Storage | EBS storage | AWS-managed snapshot storage |
| Availability Zone | Specific AZ | Can restore in any AZ in the same Region |
| Data access | Direct block device access | Restore to a volume before normal access |
| Performance | Provides configured volume performance | Snapshot restore may require initialization |
| Backup | Not itself a backup | Used as a backup |
| Encryption | Can be encrypted | Inherits source volume encryption |

## 10. Important Interview Follow-up Questions

### Q33. Does AWS automatically take EBS backups?

No. AWS does not automatically back up every EBS volume by default.

We must configure snapshots using DLM, AWS Backup, or another backup solution.

### Q34. Are EBS snapshots full or incremental?

The first snapshot is a full baseline snapshot. Subsequent snapshots are incremental and store changed blocks.

### Q35. Does deleting an EBS volume delete its snapshots?

No. EBS volumes and snapshots are separate resources.

Deleting a volume does not automatically delete its snapshots.

### Q36. Can we attach one EBS volume to two EC2 instances?

Normally, a standard EBS volume is attached to one EC2 instance at a time.

However, supported io1/io2 Multi-Attach configurations allow a volume to be attached to multiple Nitro-based EC2 instances in the same Availability Zone.

The application and filesystem must be designed for concurrent access. A normal filesystem must not be mounted for concurrent read/write access without a cluster-aware solution.

### Q37. What is Fast Snapshot Restore?

Fast Snapshot Restore (FSR) helps volumes created from a snapshot achieve full provisioned performance immediately, avoiding the usual first-read initialization performance impact.

It is useful for workloads requiring fast recovery and predictable performance.

### Q38. What is the difference between snapshot and AMI?

| Feature | EBS Snapshot | AMI |
|---|---|---|
| Purpose | Backs up an EBS volume | Template used to launch EC2 instances |
| Contains | Point-in-time volume data | Boot and launch configuration information, including references to snapshots |
| Use case | Data backup and restore | Instance creation and recovery |
| Can launch EC2 directly? | No | Yes |

## 11. 60-Second Interview Answer

**Question: Explain EBS and EBS Snapshots with a real-time scenario.**

**Answer:**

"Amazon EBS is persistent block storage used with EC2 instances. We use it for operating systems, application data, databases, and other storage requirements.

For example, if a production server has a 100 GiB EBS volume and disk usage reaches 95%, I first check filesystem utilization and identify what is consuming the space. Then I modify the EBS volume size through AWS and extend the partition and filesystem inside Linux or Windows.

For backup and disaster recovery, we use EBS snapshots. A snapshot is a point-in-time backup, and subsequent snapshots are incremental.

If an EC2 instance or volume fails, I can create a new EBS volume from the latest valid snapshot, attach it to a recovery instance, mount it, and restore the application data.

For production environments, I prefer automated backups using AWS Backup or Data Lifecycle Manager, with appropriate retention, encryption, and cross-Region copies based on the recovery requirements."

## 12. Quick Revision – Must Remember

1. EBS is persistent block storage for EC2.
2. EBS volumes are AZ-specific.
3. EBS volumes can be increased without detaching them in supported configurations.
4. Filesystem expansion is a separate operating system task.
5. EBS volume size cannot be directly reduced.
6. Root volume deletion behavior depends on DeleteOnTermination.
7. Data volumes commonly remain after instance termination, but verify the setting.
8. Snapshots are point-in-time backups.
9. First snapshot is a full baseline; subsequent snapshots are incremental.
10. Snapshots are stored in AWS-managed infrastructure backed by Amazon S3.
11. Snapshots can be copied across Regions.
12. Snapshots can be used to create volumes in different AZs.
13. Encrypted volume snapshots inherit encryption.
14. EBS backups are not automatically enabled by default.
15. Use AWS Backup or DLM for automated backup management.
16. Use FSR when immediate snapshot restore performance is important.
17. Always validate application consistency before relying on a snapshot for database recovery.

## 13. Official AWS Documentation

- [Amazon EBS Volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html)
- [EBS Volume Types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)
- [Modify an EBS Volume](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-modify-volume.html)
- [Amazon EBS Snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html)
- [How EBS Snapshots Work](https://docs.aws.amazon.com/ebs/latest/userguide/how_snapshots_work.html)
- [Create EBS Snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-creating-snapshot.html)
- [Fast Snapshot Restore](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-fast-snapshot-restore.html)
- [Amazon Data Lifecycle Manager](https://docs.aws.amazon.com/ebs/latest/userguide/snapshot-lifecycle.html)

---

**Interview Preparation Tip:** Focus especially on disk expansion, filesystem resizing, snapshot creation, incremental snapshots, restore procedures, cross-AZ recovery, encryption, and automated backups. These are practical scenarios commonly encountered in AWS infrastructure operations.
