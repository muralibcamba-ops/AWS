  1. What is Amazon EC2?
	   . Amazon EC2 (Elastic Compute Cloud) is a web service that provides resizable compute capacity in the cloud.
	   . It allows users to launch virtual servers called instances and scale them as needed. 
	2. What is an instance?
	   . An instance is a virtual server launched within the Amazon EC2 environment. It includes compute capacity, memory, storage, and networking capabilities. 
    3. How do you choose the right instance type for your application?
	   . You should consider factors such as CPU, memory, storage, and network requirements when choosing an instance type.
	   · AWS provides various instance families optimized for different use cases, such as compute-optimized, memory-optimized, storage-optimized, and GPU instances.
	   . The major EC2 instance categories are:
	     General Purpose – Balanced CPU, memory, and networking. Suitable for web servers, application servers, and general workloads. Examples: t3, m7
         Compute Optimized – Higher CPU performance for compute-intensive workloads such as batch processing, high-performance web servers, and scientific workloads. Examples: c7
         Memory Optimized – Designed for workloads that require large amounts of RAM, such as databases, in-memory caches, and real-time analytics. Examples: r7, x8
         Storage Optimized – Designed for workloads requiring high and fast local storage, such as databases, data warehousing, and distributed file systems. Examples: i7, d3
         Accelerated Computing – Uses GPUs or specialized hardware accelerators for workloads such as machine learning, AI, graphics processing, and scientific computing. Examples: g, p, inf
	4. What is an Amazon Machine Image (AMI)?
	    . An AMI is a pre-configured virtual machine image used to create EC2 instances.
		. It includes the operating system, application software, and any configurations.
	5. How can you secure your EC2 instances?
	    . You can secure EC2 instances by using security groups, which act as virtual firewalls, and Network ACLs (Access Control Lists) to control incoming and outgoing traffic.
		. You can also use IAM roles to control permissions and enable encryption for data at rest and also in transit.
	6. Explain the difference between a security group and a Network ACL.
	   Security group:
	      . Security group is Statefull - A Security Group is stateful because it keeps track of the state of network connections. If an inbound request is allowed by the Security Group, the corresponding return traffic is automatically allowed, regardless of the outbound rule. We don't need to create a separate rule specifically for the response traffic.
		  . A security group acts as a firewall at the instance level, controlling inbound and outbound traffic.
	   Network ACL:
          . Network ACL is stateless because it does not track connection state. Each inbound and outbound traffic flow is evaluated independently against the NACL rules. Therefore, if we allow inbound traffic on a particular port, we also need to make sure the corresponding outbound return traffic is allowed.
		  . A Network ACL operates at the subnet level and controls traffic entering or leaving a subnet.
	7. What is an Elastic IP address?
	    . An Elastic IP address is a static IPv4 address designed for dynamic cloud computing.
		. It allows you to mask the failure of an instance by quickly remapping the address to another instance in your account.
	8. How can you scale EC2 instances based on demand?
	    . You can use Auto Scaling to manage the scaling up or scaling down the EC2 instances.
		. Auto scaling automatically adjust the number of instances in an Auto Scaling group according to conditions you define, such as CPU utilization or network traffic.
	9. What is an EC2 instance metadata?
	    · Instance metadata is data about your instance that you can use to configure or manage the running instance.
		. It is accessed through a unique URL, usually by making an HTTP request from the instance.
		. EC2 Instance Metadata is information about an EC2 instance that can be accessed from within the instance through the EC2 (IMDS) Instance Metadata Service. 
		  It provides information such as instance ID,  AMI ID, instance type, private IP, Availability Zone, network configuration, and IAM role information. It is available through the link-local address 169.254.169.254. AWS provides IMDSv1 and IMDSv2, and IMDSv2 is recommended because it uses a session token for accessing metadata.
		From inside an EC2 instance:
		  curl http://169.254.169.254/latest/meta-data/
		  curl http://169.254.169.254/latest/meta-data/instance-id
	10. Can you attach an EBS volume to multiple EC2 instances simultaneously?
	    . No, an EBS volume can only be attached to a single EC2 instance at a time.
		· EBS volume follows one-to-one mapping.
		. It can be attached to only EC2 instance at a time.
	11. What is the difference between on-demand, reserved, and spot instances?
	    . On-Demand Instances: Pay-as-you-go instances with no upfront commitment.
		. Reserved Instances: Instances purchased with a 1- or 3-year commitment, offering significant cost savings.
		. Spot Instances: Instances with variable pricing based on supply and demand, suitable for workloads that can handle interruptions.	    
    12. How can you move an EC2 instance from one region to another?
	    . EC2 instances are Region-specific, so we cannot directly move an EC2 instance between Regions. I would create an AMI from the source instance, copy the AMI to the destination Region, and 
		  launch a new EC2 instance from that AMI. I would then recreate the required VPC/networking components, security groups, IAM role, EBS configuration, and other dependencies in the destination Region. For persistent or frequently changing application data, I would use an appropriate cross-Region replication mechanism. I would also allocate a new Elastic IP and update DNS because Elastic IPs are Region-specific. Finally, I would validate the application in the target Region before switching traffic.
	13. You have an EC2 application in us-east-1. The application stores files on EBS and uses RDS. You need to migrate it to us-west-2 with minimum downtime. How would you approach it?
	    . First, I would identify the application dependencies and create the required infrastructure in the target Region. I would create an AMI of the EC2 instance and copy it to us-west-2. For the
          EBS data, I would use EBS snapshots and copy them to the target Region. For the RDS database, I would use a cross-Region read replica to continuously replicate the database. I would also replicate any S3 data using S3 Cross-Region Replication.
		. Once the target environment is ready, I would test the application against the replicated data. During the final cutover, I would stop or quiesce application writes, allow the database replica
          to catch up, promote the RDS replica, start the application in the target Region, and update DNS or the load-balancing layer to direct users to the new environment.
    14. What is an instance profile, and how is it used?
	    . An instance profile is a container for an IAM role that you can use to pass role information to an EC2 instance at launch.
		. It allows the instance to access AWS resources securely.
    15. Can you change the instance type of a running EC2 instance?
	    Yes, I can change the instance type of an EC2 instance, but the instance normally needs to be stopped first. I would stop the instance, select "Change instance type," choose the required instance type, and start the instance again. This changes the compute resources such as CPU and memory while the EBS-backed data remains intact.
    16. Explain the concept of EBS snapshots.
	    . An EBS snapshot is a point-in-time copy of an EBS volume. 
		. It can be used to create backups, migrate data between regions, or create new volumes.
    17. How can you ensure high availability for your EC2 instances?
	    . We can deploy instances across multiple Availability Zones (AZs) within a region
		. We can have the instances behind Elastic Load Balancing (ELB) to distribute traffic.
    18. What is the difference between an instance store and an EBS volume?
	    Instance Store is temporary, local storage physically attached to the EC2 host. It provides high-performance storage but is ephemeral, so it should be used for temporary data such as cache and scratch space. EBS is persistent network-attached block storage designed for durable data such as operating systems, applications, and databases. EBS volumes can be detached, reattached, resized, and backed up using snapshots, whereas Instance Store cannot be treated as persistent storage.
    19. What is the role of the UserData property when launching an EC2 instance?
	    EC2 User Data is a bootstrap script or configuration provided during instance launch. It is commonly used to automate the initial configuration of an EC2 instance, such as installing packages, configuring services, creating directories or users, and deploying or starting an application. On Linux, User Data is commonly processed by cloud-init during the initial boot. It helps eliminate manual configuration and is especially useful when launching instances through automation tools such as Terraform.
    20. Can you share an AMI with other AWS accounts?
	    . Yes, you can share an AMI with specific AWS accounts by making it public or by using resource sharing through AWS Organizations.
	21. What is the default limit on the number of instances you can launch in an AWS region?
	    . First, I would check the EC2 service quotas for the specific Region and instance family, particularly the On-Demand vCPU quota. I would also check whether there are other constraints 
		  such as subnet IP availability, EBS quotas, security-group limits, or account-level restrictions. If the required vCPU quota is higher than the current limit, I would request a quota increase through AWS Service Quotas.
		. EC2 capacity is controlled primarily through service quotas, including On-Demand vCPU quotas, which vary by Region and instance family. Quota increases can be requested through 
		  AWS Service Quotas
	22. How can you access your Linux-based EC2 instance if you lose the private key?
	    . If I lose the private key for a Linux EC2 instance, I cannot simply download the original private key again from AWS. I would need an alternative recovery method. The approach depends on what
          access mechanisms are already available. For example, I can use AWS Systems Manager Session Manager if the instance is configured with SSM, or I can use an administrative recovery process involving the root EBS volume to replace the SSH authorized key.
		. You have a production Linux EC2 instance. The administrator accidentally deleted the SSH private key. SSM is not configured. How will you recover access?
		   I cannot recover the original private key from AWS. Since SSM isn't available, I would use an approved recovery procedure. I would stop the affected EC2 instance, detach its root EBS volume, attach it to a temporary helper EC2 instance, mount the filesystem, and add the public key corresponding to a newly generated private key to the appropriate user's .ssh/authorized_keys. I would then unmount and detach the volume, attach it back to the original instance, start the instance, and test SSH access using the new key. I would also verify ownership and permissions on the .ssh directory and authorized_keys file.
		 How can you access your Linux-based EC2 instance if you lose the private key?
		  Any Methods which requires a stop and start of the instance. Be aware of the following:
		   . If your instance is instance store-backed or has instance store volumes containing data, then the data is lost when you stop the instance. Be sure that you back up any data that 
		     you want to keep on the instance store volume.
		   . Stopping and restarting the instance changes the public IP address of your instance. It's a best practice to use an Elastic IP address instead of a public IP address when routing 
		     external traffic to your instance.
	23. What is the use of Amazon Machine Images (AMIs) for EC2 instances?
	    . AMI stands for Amazon Machine Image. It is a template that contains the information required to launch an EC2 instance, including the operating system, applications, configuration, and 
		  root volume information. We can use an AMI to launch multiple EC2 instances with a consistent configuration.
		. You have configured an EC2 server with your company's standard packages, monitoring agent, security configuration, and application dependencies. You need to launch 50 identical servers. 
		   What would you do?
		   I would create a golden AMI from the properly configured EC2 instance and use that AMI to launch the required instances. For production environments, I could integrate the AMI with an Auto Scaling Group so that new instances are automatically launched from the approved image. This provides consistency and reduces manual configuration.
	24. Explain the concept of an EC2 instance's root device and block devices.
	    . The root device is the main storage device used by an instance to boot the operating system.
		. Block devices are additional storage volumes that can be attached to instances for storing data.
	25. How does CloudWatch help in monitoring EC2 instances?
	    .  Amazon CloudWatch is AWS's monitoring and observability service. For EC2, it collects metrics such as CPU utilization, network traffic, and disk operations. We can also use the 
		   CloudWatch Agent to collect additional OS-level metrics and log files. We can create CloudWatch alarms based on thresholds and send notifications through SNS or trigger automated actions such as Auto Scaling. CloudWatch dashboards can also be used to visualize the health and performance of EC2 infrastructure.
		. Your EC2 server's CPU suddenly reaches 95%. How would you detect and respond to it?
		   I would monitor the EC2 instance using CloudWatch metrics, particularly CPUUtilization. I would create a CloudWatch alarm with an appropriate threshold and evaluation period. When the threshold is breached, the alarm can send an SNS notification to the operations team. I would then investigate the instance using OS-level metrics and logs. If the workload is expected and the application is behind an Auto Scaling Group, I could use the CloudWatch alarm as part of a scaling policy to automatically add capacity.
	26. Can you resize an EBS volume attached to a running EC2 instance?
	    . Yes. Amazon EBS supports Elastic Volumes, so I can increase the size of an EBS volume while it is attached to a running EC2 instance. After modifying the EBS volume, I must also 
		  extend the partition and filesystem inside the operating system so that the additional space becomes usable.
		. Your production EC2 server is running out of disk space. There is no maintenance window available. What would you do?
		  First, I would verify whether the issue is filesystem capacity, inode exhaustion, or an application-level problem. If the EBS volume needs more capacity, I can use EBS Elastic Volumes to increase the volume size while the EC2 instance remains running. After the AWS-side modification completes, I would extend the partition if required and then grow the filesystem using the appropriate Linux command, such as xfs_growfs for XFS or resize2fs for ext4. Finally, I would verify the available capacity using df -h and monitor the application.
	27. What is the difference between horizontal and vertical scaling?
	    . Horizontal scaling involves adding more instances to distribute the load.
		. Vertical scaling involves increasing the resources (CPU, memory, etc.) of an existing instance.
	28. How does Amazon CloudWatch Auto Scaling work?
	    . Auto Scaling can be used to scale up and scale down the EC2 instances.
		· Amazon CloudWatch Auto Scaling allows you to scale your Amazon EC2 instances based on conditions you define, such as CPU utilization, and ensures that the desired number of instances
		  are available to handle the load.
	29. What is the significance of an Elastic Network Interface (ENI)?
	    . An Elastic Network Interface, or ENI, is a virtual network interface for an EC2 instance. It acts like a virtual network card and contains network information such as private IP addresses,
          secondary IPs, IPv6 addresses, MAC address, Elastic IP association, security groups, subnet and VPC. ENIs are useful for multiple network interfaces, traffic separation, and failover scenarios because a secondary ENI can be moved between compatible EC2 instances
		. An EC2 instance can have multiple ENIs, and each ENI can have multiple private IP addresses. The primary ENI has a primary private IP, while additional IPs on an ENI are called secondary
          private IPs.
	30. Can you attach an IAM role to an existing EC2 instance?
	    · Yes, you can attach an IAM role to an existing EC2 instance using the AWS Management Console, CLI or SDKs.
		. For this, you do not have to stop the instance.
# AWS VPC, Subnet, NACL & EC2 Connectivity – Scenario-Based Interview Questions

## 1. EC2 Instance in a Public Subnet Cannot Access the Internet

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

## 2. EC2 Instance in a Private Subnet Cannot Access the Internet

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

## 3. EC2 Instance Can Access the Internet but Cannot Be Accessed Through SSH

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

## 4. EC2 Instance Cannot Communicate With Another EC2 Instance in the Same VPC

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

## 5. EC2 Instances in Different VPCs Cannot Communicate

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

## 6. EC2 Connectivity Fails After Modifying NACL Rules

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

## 7. EC2 Instance Can Be Accessed From One IP but Not Another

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

## 8. EC2 Instance Can Ping Another Instance but Application Connection Fails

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

## 9. EC2 Instance Cannot Resolve Domain Names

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

## 10. EC2 Instance Connectivity Fails After Moving It to Another Subnet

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

## 11. EC2 Instance Connectivity Fails Because of an Incorrect Route Table Association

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

## 12. EC2 Instance Cannot Communicate With S3 or DynamoDB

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

## 13. EC2 Instance in a Private Subnet Cannot Connect to an On-Premises Server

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

## 14. EC2 Instance Is Unreachable After Enabling a New NACL DENY Rule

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

## 15. EC2 Instance Cannot Communicate Across VPCs Because of Overlapping CIDR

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

# 16. Quick Revision: Security Group vs NACL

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

# 17. Important Ports to Remember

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

# 18. AWS Connectivity Troubleshooting Tools

| AWS Tool | Purpose |
|---|---|
| VPC Flow Logs | Identify accepted and rejected network traffic |
| VPC Reachability Analyzer | Analyze network paths between AWS resources |
| Network Access Analyzer | Identify network access paths against security requirements |
| AWS CloudTrail | Track changes to route tables, SGs, NACLs, and other AWS resources |
| EC2 Serial Console | Troubleshoot supported instance OS and boot issues |
| Systems Manager Session Manager | Access managed instances without inbound SSH/RDP |
| CloudWatch | Monitor network metrics and alarms |

# 19. Golden Interview Troubleshooting Sequence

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
		
