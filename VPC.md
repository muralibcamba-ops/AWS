# AWS VPC, VPN & Network Connectivity – Interview Quick Reference

**Target role:** Experienced AWS Cloud SysAdmin / Cloud Engineer  
**Purpose:** Quick interview revision | Scenario-based troubleshooting  
**Section:** VPC, Site-to-Site VPN, Direct Connect, Transit Gateway, VPC Peering and Network Diagnostics

---

## 1. VPC Fundamentals

### Q1. What is an Amazon VPC?
https://www.youtube.com/watch?v=igGqqIhakmI&list=PLnzMSjevC5DLrxG-TfBnIXEzK9JL4WrfJ&index=9&pp=iAQB  ( CIDR Explained Simply | IP Addressing, Network vs Host & Subnet Mask )
https://www.youtube.com/watch?v=E-aAnLspKi4&list=PLnzMSjevC5DLrxG-TfBnIXEzK9JL4WrfJ&index=8          ( VPC & Subnets Explained | Public vs Private Subnet )
**Answer:**

Amazon VPC (Virtual Private Cloud) is a logically isolated network in AWS where we deploy and manage cloud resources.

It allows us to define:
- IPv4/IPv6 CIDR ranges.
- Public and private subnets across Availability Zones.
- Route tables, Internet Gateways and NAT Gateways.
- Security Groups and Network ACLs.
- VPN and Direct Connect connectivity to on-premises networks.

**Example – Three-tier application:**

- Public subnets: Application Load Balancer.
- Private application subnets: EC2 application servers.
- Private database subnets: RDS.
- Internet Gateway: Internet connectivity for public subnets.
- NAT Gateway: Outbound internet access for private-subnet workloads.
- Security Groups: Restrict communication between application tiers.

This architecture provides network isolation, security, scalability and high availability.

### Q2. How do you establish secure connectivity between an on-premises data center and AWS?
https://www.youtube.com/watch?v=f_fIGJ26aKE&list=PLnzMSjevC5DLrxG-TfBnIXEzK9JL4WrfJ&index=20   ( Site-to-Site VPN )
**Answer:**

The two common options are:

1. **AWS Site-to-Site VPN** 
   - Establishes encrypted IPsec tunnels over the public internet.
   - Suitable for secure connectivity, backup connectivity and faster deployment.
   - AWS provides two tunnels per VPN connection for availability.

2. **AWS Direct Connect**
   - Provides a dedicated private network connection between the data center and AWS.
   - Offers more consistent network performance and bandwidth than internet-based connectivity.
   - Direct Connect traffic is not encrypted by default.

**Production design:** Use Direct Connect when predictable network performance and high bandwidth are required. If encryption is mandatory, use an appropriate encryption solution, such as an IPsec VPN over Direct Connect where supported. Consider a Site-to-Site VPN as backup connectivity.

Configure redundant connectivity, routing and monitoring.

### Q3. What is AWS Transit Gateway?

**Answer:**

AWS Transit Gateway is a centralized network hub that connects multiple VPCs and on-premises networks.

- Uses a hub-and-spoke architecture.
- Avoids maintaining a large number of individual VPC peering connections.
- Supports centralized routing using Transit Gateway route tables.
- Can connect VPCs, Site-to-Site VPNs and Direct Connect through a Direct Connect Gateway.
- Supports segmentation by associating attachments with different Transit Gateway route tables.

**Example:** If an organization has 20 VPCs across multiple accounts, attach the VPCs to a Transit Gateway and manage communication centrally instead of creating many peering connections.

### Q4. What is VPC Peering? https://www.youtube.com/watch?v=5qL6tCrTnGE&list=PLnzMSjevC5DLrxG-TfBnIXEzK9JL4WrfJ&index=12 ( AWS VPC Peering Explained )
**Answer:**

VPC Peering creates private network connectivity between two VPCs using their private IP addresses.

- Supports VPCs in the same or different AWS accounts.
- Supports same-Region and inter-Region peering.
- Traffic stays on the AWS network; public internet connectivity is not required.
- Route tables in both VPCs must contain routes to the peer CIDR.
- Security Groups and NACLs must permit the required traffic.

**Limitations:**
- No transitive routing. A VPC cannot use another peered VPC as a transit point.
- The VPC CIDR ranges must not overlap.
- Peering is a one-to-one connection; additional VPCs require additional connections.
- A VPC supports up to 125 active peering connections by default, subject to applicable quotas.

**Alternatives:** Transit Gateway for hub-and-spoke connectivity; AWS PrivateLink for private service access without full VPC-to-VPC network connectivity.

---

## 2. AWS Site-to-Site VPN https://www.youtube.com/watch?v=f_fIGJ26aKE&list=PLnzMSjevC5DLrxG-TfBnIXEzK9JL4WrfJ&index=20 ( AWS Site-to-Site VPN )

### Q5. What is AWS Site-to-Site VPN?

**Answer:**

AWS Site-to-Site VPN establishes encrypted IPsec connectivity between an on-premises network and an AWS VPC.

Main components:

- **Customer Gateway (CGW):** AWS resource representing the customer-side VPN device and its public IP address. It can also include BGP ASN information.
- **Virtual Private Gateway (VGW):** AWS VPN endpoint attached to a VPC.
- **Transit Gateway (TGW):** Can be used as the AWS-side VPN endpoint when connecting to multiple VPCs or a centralized network.
- **VPN Connection:** Defines the Site-to-Site VPN between the customer gateway and VGW/TGW.
- **VPN tunnels:** AWS provides two tunnels per Site-to-Site VPN connection.

**Routing:**
- Static routing: Manually configure the remote network prefixes.
- Dynamic routing: Use BGP to exchange routes when supported by the customer device and VPN configuration.

### Q6. How would you connect multiple branch offices to AWS?

**Answer:**

For example, if the organization has branch offices in Bangalore, Mumbai and Hyderabad:

1. Configure a Customer Gateway for each branch VPN device/public IP.
2. Create a Site-to-Site VPN connection for each branch.
3. Use a Virtual Private Gateway for a simple single-VPC design, or a Transit Gateway for centralized multi-VPC connectivity.
4. Configure both VPN tunnels at each branch device.
5. Configure BGP where supported, or configure static routes.
6. Update AWS and on-premises route tables/firewalls.
7. Monitor tunnel status and routing.

This provides encrypted connectivity without requiring a dedicated physical connection.

### Q7. What is the difference between VGW and TGW?

| Feature | Virtual Private Gateway (VGW) | Transit Gateway (TGW) |
|---|---|---|
| Design | VPC-level VPN endpoint | Central network hub |
| Typical use | VPN to one VPC | Multiple VPCs and networks |
| Routing | VPC route tables | TGW route tables and VPC route tables |
| Scalability | Simpler, smaller designs | Large hub-and-spoke designs |
| Segmentation | More limited | Multiple TGW route tables and attachment associations |

### Q8. How many tunnels are available in an AWS Site-to-Site VPN connection?

**Answer:**

AWS provides two IPsec VPN tunnels per Site-to-Site VPN connection for high availability.

Configure both tunnels on the customer gateway device. If one tunnel becomes unavailable, traffic can use the other tunnel, depending on routing and device configuration.

Do not assume that both tunnels will always carry traffic simultaneously. Actual traffic distribution and failover behavior depend on routing configuration.

### Q9. What is the difference between static and dynamic VPN routing?

| Static routing | Dynamic routing |
|---|---|
| Routes are manually configured | Routes are exchanged using BGP |
| Suitable for simpler networks | Suitable for changing or larger networks |
| Route changes require manual updates | BGP can advertise route changes |
| No BGP peering required | BGP peering and ASN configuration required |

---

## 3. VPC Flow Logs

### Q10. What are VPC Flow Logs? https://www.youtube.com/watch?v=xrs-EsgWADA ( VPC Flow Logs Explained )

**Answer:**

VPC Flow Logs capture metadata about IP traffic going to and from network interfaces in a VPC.

**Key points:**
- Enable at VPC, subnet or ENI level.
- Capture `ACCEPT`, `REJECT` or `ALL` traffic.
- Publish to CloudWatch Logs, Amazon S3 or Amazon Data Firehose.
- Capture source/destination IPs, ports, protocol, action and other metadata.
- Do not capture packet payload/content.
- Flow Logs are not real-time; delivery can take several minutes.
- They do not affect the network traffic path.
- Maximum aggregation interval can be configured as 1 minute or 10 minutes, depending on the supported configuration.

**For packet-level inspection:** Use VPC Traffic Mirroring, which copies traffic from supported network interfaces to monitoring appliances.

### Q11. How do you use VPC Flow Logs to troubleshoot an EC2 connectivity issue?

**Answer:**

Check the Flow Logs for the source and destination ENIs.

- `ACCEPT`: Traffic was permitted by the applicable network controls represented in the flow record.
- `REJECT`: Traffic was rejected by a security control, commonly a Security Group or NACL.

**Important:** Flow Logs show traffic metadata and the recorded action. They do not always identify the exact rule responsible. Correlate with Security Group, NACL and route-table configuration.

### VPC Flow Logs – Example 1: Inbound Accepted, Return Traffic Rejected

**Inbound traffic:**
```text
2 123456789010 eni-1235b8ca123456789 123.111.5.6 55.66.7.8 20987 22 6 20 4249 1418530010 1418530070 ACCEPT OK
```

**Return traffic:**
```text
3 123456789010 eni-1235b8ca123456789 55.66.7.8 123.111.5.6 20987 45678 6 20 4249 1418530010 1418530070 REJECT OK
```

**Interpretation:**
- Inbound SSH traffic from the client was accepted.
- Return traffic was rejected.
- A stateless NACL rule may be missing for the return/ephemeral port range.

**Troubleshooting:** Check inbound and outbound NACL rules, including ephemeral ports. Security Groups are stateful, while NACLs are stateless.

### VPC Flow Logs – Example 2: Inbound Traffic Rejected

```text
2 123456789010 eni-1235b8ca123456789 123.111.5.6 55.66.7.8 20987 22 6 20 4249 1418530010 1418530070 REJECT OK
```

**Interpretation:**
- The inbound SSH flow was rejected.
- Check the EC2 Security Group inbound rule and subnet NACL inbound rule.
- Also verify that the source IP and destination port match the expected configuration.

**Remember:** A `REJECT` record alone does not conclusively distinguish a Security Group rejection from a NACL rejection.

---

## 4. Reachability Analyzer vs Network Access Analyzer

### Q12. What is VPC Reachability Analyzer? https://www.youtube.com/watch?v=VQG8148ruiM ( Reachability Analyzer | Troubleshoot VPC Networking Issues at Scale )

**Answer:**

Reachability Analyzer performs static network configuration analysis to determine whether a path exists between a specified source and destination.

It evaluates supported network components, including:
- Security Groups.
- Network ACLs.
- Route tables.
- Gateways and other supported network components.

**Key points:**
- Identifies configuration blockers in a network path.
- Provides a hop-by-hop analysis.
- Does not send actual network packets.
- Useful for troubleshooting connectivity between resources.

**Console path:** VPC / Network Manager → Reachability Analyzer → Create and analyze path.

**Example:** Check whether an EC2 instance can reach an RDS instance on TCP port 3306.

### Q13. What is VPC Network Access Analyzer? https://www.youtube.com/watch?v=vMJWnLUGtA8 ( Network Access Analyzer | Detect Unintended VPC Peering Access )

**Answer:**

Network Access Analyzer identifies network paths that match defined network access requirements or security scopes.

It helps identify:
- Unintended internet exposure.
- Overly permissive network access.
- Unwanted connectivity between network resources.
- Paths that violate an organization's network security requirements.

**Key concepts:**
- **Network Access Scope:** Defines the network access conditions to analyze.
- **MatchPaths:** Defines paths to include in the analysis.
- **ExcludePaths:** Defines paths to exclude from the analysis.
- **Findings:** Paths matching the defined scope.

It analyzes network configuration without sending actual traffic.

### Q14. What is the difference between Reachability Analyzer and Network Access Analyzer?

| Reachability Analyzer | Network Access Analyzer |
|---|---|
| Analyzes a specific source-to-destination path | Analyzes paths matching a defined network access scope |
| Answers whether resource A can reach resource B | Identifies paths that match intended or unintended access conditions |
| Shows configuration blockers | Identifies potential network exposure and access-policy violations |
| Used for connectivity troubleshooting | Used for network security and exposure reviews |

**Quick memory tip:**
- Reachability Analyzer: Can A reach B?
- Network Access Analyzer: Which paths match my network access/security scope?

---

## 5. VPC Peering – Important Interview Points

### Q15. What are the limitations of VPC Peering?

**Answer:**

1. No transitive routing.
2. VPC CIDR ranges cannot overlap.
3. Both VPC route tables must have the required routes.
4. Security Groups and NACLs must allow the traffic.
5. Peering does not provide centralized hub-and-spoke routing.
6. A VPC supports up to 125 active peering connections by default, subject to quotas.

### Q16. Two VPCs are peered, but EC2 instances cannot communicate. How do you troubleshoot?

**Answer:**

Check in this order:

1. Confirm the VPC peering connection is `Active`.
2. Confirm the VPC CIDR ranges do not overlap.
3. Check the route table associated with the source subnet. Add the destination VPC CIDR with the peering connection as target.
4. Check the destination subnet route table for the return route.
5. Verify Security Group inbound/outbound rules.
6. Verify NACL inbound/outbound rules.
7. Check host firewall and application listening port.
8. Use VPC Flow Logs and Reachability Analyzer to identify network-level blockers.

**Important:** A peering connection does not automatically add routes to route tables.

---

## 6. Site-to-Site VPN – Lab Architecture and Configuration

### Lab architecture from the supplied notes

**AWS Region:** N. Virginia (AWS side) and Ohio (simulated customer/on-premises side).

| Component | AWS-side VPC | Simulated on-premises VPC |
|---|---|---|
| VPC CIDR | `10.0.0.0/16` | `192.168.0.0/16` |
| Subnets | Private: `10.0.0.0/24` | Public: `192.168.0.0/24`; private: `192.168.100.0/24` |
| VPN endpoint | Virtual Private Gateway | Libreswan VPN server on public EC2 |
| Workload | Private EC2 | Private customer EC2 |

**Traffic objective:** Private EC2 in the AWS VPC communicates with private EC2 in the simulated on-premises VPC through an IPsec VPN tunnel.

### Prerequisites

1. Create the two VPCs using the CIDRs above.
2. Create the AWS-side private subnet.
3. Create the simulated on-premises public and private subnets.
4. Attach an Internet Gateway to the simulated on-premises VPC.
5. Create and associate the required route tables.
6. Create Security Groups to permit the required SSH and ICMP test traffic.
7. Launch the AWS private EC2, VPN-server EC2 and customer private EC2.
8. Create/use the required key pair to access the private customer EC2 through the VPN server.

### VPN setup steps

1. Create a **Virtual Private Gateway** and attach it to the AWS-side VPC.
2. Create a **Customer Gateway** using the public IP of the Libreswan VPN server. Configure the appropriate BGP ASN if using dynamic routing.
3. Create the **Site-to-Site VPN connection** between the Customer Gateway and Virtual Private Gateway.
4. Download the AWS VPN configuration for the appropriate customer gateway platform/reference.
5. Install and configure Libreswan on the public VPN-server EC2.
6. Configure the two IPsec tunnels using the downloaded AWS configuration as the source of truth.
7. Configure routes on both sides.
8. Test private IP connectivity between the two private EC2 instances.

### Libreswan commands from the lab notes

```bash
sudo yum install libreswan -y

sudo systemctl start ipsec.service

sudo systemctl status ipsec.service
```

Useful additional checks:

```bash
sudo systemctl enable ipsec.service
sudo ipsec status
sudo ipsec trafficstatus
sudo journalctl -u ipsec -n 100 --no-pager
```

The following algorithms appeared in the supplied lab notes:

```text
phase2alg=aes128-sha256
ike=aes128-sha256;modp2048
```

**Important:** These are lab configuration examples, not universal values. Use the exact supported IKE/IPsec proposals, tunnel inside addresses, pre-shared keys, lifetimes and other parameters from the downloaded AWS VPN configuration. The AWS and customer gateway proposals must match.

### Important lab notes

- Disable **Source/Destination Check** on the EC2 VPN server because it forwards traffic between networks.
- Enable IP forwarding on the VPN server operating system.
- Configure the required Linux firewall/forwarding rules.
- Ensure the VPN server's Security Group and subnet NACL permit the required IPsec traffic and test traffic.
- Configure return routes on both sides.
- Ensure the simulated on-premises private EC2 uses the VPN server as the appropriate next hop where required by the lab routing design.
- Do not expose SSH broadly in production; restrict access to trusted management IP ranges.

### Route table concept

| Route table | Destination | Target |
|---|---|---|
| AWS VPC route table | `10.0.0.0/16` | Local |
| AWS VPC route table | `192.168.0.0/16` | VGW |
| Simulated on-premises route table | `192.168.0.0/16` | Local |
| Simulated on-premises route table | `10.0.0.0/16` | VPN server / appropriate VPN route target, according to the lab design |

**Routing note:** The VPN server is an EC2-based customer gateway in this lab. The route target and forwarding design must match the actual topology. A normal AWS-managed Site-to-Site VPN uses a VGW or TGW as the AWS VPN endpoint; the customer gateway device is outside AWS or simulated by the Libreswan EC2 in this exercise.

---

## 7. Additional Real-Time VPN Troubleshooting Scenarios

> The following are additional interview scenarios based on common AWS Site-to-Site VPN operations. They extend the supplied notes.

### Q17. AWS Site-to-Site VPN tunnel status is DOWN. How do you troubleshoot?

**Answer:**

Follow a layered troubleshooting approach:

1. Check the VPN connection and both tunnel statuses in the AWS Console.
2. Verify the Customer Gateway public IP is correct and reachable.
3. Check whether the on-premises firewall permits UDP 500 and UDP 4500, and ESP (IP protocol 50) where applicable.
4. Verify IKE/IPsec version and Phase 1/Phase 2 encryption, integrity, DH/PFS and lifetime settings.
5. Verify the pre-shared key for the affected tunnel.
6. Check NAT traversal settings if the customer gateway is behind NAT.
7. Review customer gateway logs and AWS VPN tunnel logs/CloudWatch metrics where configured.
8. Confirm the customer gateway is configured for both AWS tunnels.

**Common causes:** Incorrect PSK, mismatched proposals, blocked UDP 500/4500, incorrect peer IP, NAT/firewall issues or device configuration errors.

### Q18. VPN tunnel is UP, but EC2 instances on-premises cannot communicate with AWS. What do you check?

**Answer:**

A tunnel being UP confirms IPsec negotiation, not end-to-end application connectivity.

Check:

1. AWS VPC route table has the on-premises CIDR pointing to the VGW/TGW.
2. On-premises routing table has the AWS VPC CIDR pointing to the VPN.
3. For BGP, verify routes are advertised and received.
4. Verify Security Group inbound/outbound rules.
5. Verify subnet NACL rules in both directions.
6. Check on-premises firewall policies.
7. Verify host firewall and application port.
8. Check VPC Flow Logs and VPN tunnel metrics/logs.
9. Confirm there is no overlapping CIDR or incorrect/more-specific route.

### Q19. VPN tunnel is UP, but BGP status is DOWN. What could be the reason?

**Answer:**

Check the BGP configuration on both ends:

- Correct customer gateway ASN and AWS-side ASN.
- Correct tunnel inside IP addresses.
- Correct BGP neighbor IP.
- BGP enabled and configured on the customer gateway.
- TCP port 179 permitted between the BGP peers.
- No firewall or ACL blocking BGP.
- Customer gateway is advertising the expected prefixes.

Check the customer device's BGP neighbor state and logs. Also verify the VPN tunnel is operational before investigating BGP.

### Q20. VPN tunnel is UP, but AWS is not receiving the on-premises routes. How do you troubleshoot?

**Answer:**

For a BGP VPN:

1. Check BGP neighbor state.
2. Verify the on-premises device is advertising the correct prefixes.
3. Check the AWS VPN route propagation settings for the VGW, or the relevant TGW route-table configuration.
4. Verify the routes appear in the AWS route table/TGW route table.
5. Check route limits and whether prefixes are filtered.
6. Verify the advertised CIDRs do not conflict with AWS VPC CIDRs.

For static VPN routing, confirm the required remote network prefixes are configured in the VPN connection and the AWS route table.

### Q21. VPN traffic works from AWS to on-premises, but not from on-premises to AWS. What could be the issue?

**Answer:**

This commonly indicates a missing return route or asymmetric routing.

Check:

- AWS route table contains the on-premises CIDR via VGW/TGW.
- On-premises route table contains the AWS VPC CIDR via the VPN.
- Security Group permits the required traffic.
- NACL permits inbound and outbound traffic, including return/ephemeral ports.
- Stateful firewalls and routing policies are not sending return traffic through a different path.
- The correct VPN tunnel and route are being selected.

Use Flow Logs and packet captures on the customer gateway to determine where traffic stops.

### Q22. VPN tunnel frequently goes DOWN and UP. How do you investigate?

**Answer:**

1. Review VPN tunnel state-change events and logs.
2. Check AWS CloudWatch VPN metrics, including tunnel state and available tunnel data metrics.
3. Check customer gateway CPU, memory and interface health.
4. Check ISP connectivity, packet loss and latency.
5. Check firewall timeouts and UDP 500/4500 handling.
6. Verify IKE/IPsec lifetimes and rekey configuration.
7. Check whether both tunnels are configured correctly.
8. Review device logs for DPD (Dead Peer Detection) failures and negotiation errors.

**Likely causes:** Unstable internet/ISP, firewall timeout, device overload, mismatched lifetimes or rekey issues.

### Q23. VPN is established, but large file transfers fail or applications experience intermittent timeouts. What do you check?

**Answer:**

Investigate MTU and fragmentation issues.

1. Check the VPN tunnel MTU and effective path MTU.
2. Check whether Path MTU Discovery is working.
3. Verify ICMP messages required for PMTUD are not blocked.
4. Test with progressively larger packets and the Don't Fragment option where supported.
5. Review MSS clamping on the customer gateway if required.
6. Check packet drops, retransmissions and interface errors.

**Interview point:** IPsec encapsulation adds overhead and reduces the effective MTU. Small packets may work while larger packets fail.

### Q24. One VPN tunnel is DOWN, but the second tunnel is UP. Will connectivity stop?

**Answer:**

Not necessarily. AWS provides two tunnels for redundancy. If the customer gateway is configured for both tunnels and routing is correct, traffic can continue through the available tunnel.

Check:
- Whether both tunnels are configured on the customer gateway.
- Whether the available tunnel is established.
- BGP route selection or static route configuration.
- Whether traffic has converged to the working tunnel.

Investigate and restore the failed tunnel rather than treating the remaining tunnel as a permanent replacement.

### Q25. VPN tunnel is UP, but only one subnet can communicate with on-premises. Why?

**Answer:**

Possible causes:

- The AWS route table associated with the working subnet has the VPN route, but another subnet's route table does not.
- The on-premises device does not have a route for the second subnet.
- Security Groups or NACLs differ between subnets.
- BGP advertisements or route filters do not include all required prefixes.
- A more-specific route or overlapping CIDR causes traffic to take another path.

Compare route tables, subnet associations, security rules and advertised prefixes for both subnets.

### Q26. VPN traffic stops after a firewall change on-premises. How do you troubleshoot?

**Answer:**

1. Review the firewall change and identify modified policies.
2. Verify UDP 500 and UDP 4500 are allowed; check ESP where applicable.
3. Confirm traffic between the tunnel peer public IPs is permitted.
4. Check policies for the AWS and on-premises private CIDRs.
5. Verify return traffic and NAT exemption/no-NAT rules where required.
6. Check whether the firewall is dropping BGP TCP 179.
7. Review firewall logs and VPN tunnel logs.
8. Test tunnel negotiation and then end-to-end application connectivity.

### Q27. How do you monitor AWS Site-to-Site VPN?

**Answer:**

Use:
- **CloudWatch metrics:** Monitor tunnel state and available tunnel traffic metrics.
- **CloudWatch alarms:** Alert when a tunnel goes down.
- **VPN logs:** Enable tunnel logging to CloudWatch Logs where supported.
- **AWS Health/Dashboard:** Review service or resource events where relevant.
- **Customer gateway monitoring:** Monitor interface status, BGP peers, CPU, packet loss and device logs.
- **EventBridge:** Use supported VPN state-change events to trigger notifications or automation.

For production, monitor both tunnels and test actual end-to-end reachability, not only tunnel status.

### Q28. What is the difference between VPN tunnel status and application connectivity?

**Answer:**

- **Tunnel status UP:** IPsec tunnel negotiation is established.
- **BGP UP:** Dynamic routing peering is established.
- **Route present:** The network has a route to the destination.
- **Application reachable:** Routing, security controls, host firewall and application service are all working.

A VPN can be UP while application traffic fails due to missing routes, Security Groups, NACLs, firewalls or application issues.

### Q29. How would you design highly available connectivity between AWS and an on-premises data center?

**Answer:**

For a production environment:

1. Use redundant Site-to-Site VPN tunnels and configure both on the customer gateway.
2. Use BGP where supported for dynamic route exchange and failover.
3. For higher bandwidth and predictable performance, consider redundant Direct Connect connections.
4. Use Site-to-Site VPN as backup connectivity for Direct Connect where appropriate.
5. Consider Transit Gateway for centralized connectivity across multiple VPCs.
6. Avoid single points of failure in customer gateway devices, circuits and power.
7. Monitor tunnel status, BGP state, packet loss and end-to-end application availability.
8. Test failover periodically.

---

## 8. EC2 VPN Server – Source/Destination Check

### Q30. Why should Source/Destination Check be disabled on an EC2 VPN instance?

**Answer:**

By default, EC2 instances must be the source or destination of traffic they send or receive.

A VPN instance acting as a router forwards traffic between networks. The forwarded packets may have source and destination IPs other than the VPN instance's own IP.

Therefore, disable Source/Destination Check on the VPN EC2 network interface/instance.

**Console:** EC2 → Instances → Select VPN instance → Actions → Networking → Change source/destination check → Stop.

**Important:** Disabling this setting alone is not sufficient. Enable OS IP forwarding, configure firewall/forwarding rules, routes and Security Groups/NACLs.

---

## 9. Quick Troubleshooting Checklist

| Symptom | First checks |
|---|---|
| VPN tunnel DOWN | Peer public IP, UDP 500/4500, PSK, IKE/IPsec proposals, device logs |
| Tunnel UP, no traffic | AWS/on-prem routes, SG, NACL, firewall, host/application |
| BGP DOWN | ASN, tunnel inside IPs, neighbor IP, TCP 179, BGP configuration |
| AWS not learning routes | BGP advertisements, route propagation, TGW route table, filters |
| One-way traffic | Return route, NACL ephemeral ports, asymmetric routing |
| Large packets fail | MTU, fragmentation, PMTUD, MSS |
| Tunnel flapping | ISP stability, DPD, rekey/lifetime, firewall timeout, device health |
| Only one subnet works | Subnet route-table association, advertised prefixes, SG/NACL |
| EC2 VPN appliance not forwarding | Source/Destination Check, OS IP forwarding, firewall/forwarding rules |
| Peering active but no connectivity | Routes on both sides, SG, NACL, host firewall, non-overlapping CIDRs |

### Useful AWS Console locations

- **VPC → Your VPCs:** CIDR and VPC configuration.
- **VPC → Subnets:** Subnet CIDR and route-table association.
- **VPC → Route Tables:** Local, IGW, NAT, VGW, TGW and peering routes.
- **VPC → Security Groups / Network ACLs:** Traffic controls.
- **VPC → Site-to-Site VPN Connections:** Tunnel status and VPN configuration.
- **VPC → Virtual Private Gateways / Customer Gateways:** VPN endpoints.
- **VPC → Transit Gateways:** Attachments and TGW route tables.
- **VPC → Peering Connections:** Peering status.
- **VPC → Reachability Analyzer:** Specific path analysis.
- **VPC → Network Access Analyzer:** Network access scope analysis.
- **VPC → Flow Logs:** Traffic metadata.
- **CloudWatch → Metrics / Alarms / Logs:** VPN and network monitoring.

---

## 10. Last-Minute Interview Revision

- **VPC:** Logically isolated AWS network.
- **Public subnet:** Has a route to an Internet Gateway; internet reachability also requires appropriate public addressing and security controls.
- **Private subnet:** No direct route to an Internet Gateway; outbound internet access may use NAT.
- **Security Group:** Stateful, attached to network interfaces/resources.
- **NACL:** Stateless, subnet-level; allow inbound and outbound return traffic explicitly.
- **VPC Peering:** Private one-to-one connectivity; no transitive routing.
- **Transit Gateway:** Central hub for multiple VPCs and networks.
- **Site-to-Site VPN:** Encrypted IPsec connectivity over the internet.
- **Direct Connect:** Dedicated private connectivity; encryption is not automatic.
- **VGW:** VPN endpoint attached to a VPC.
- **CGW:** AWS resource representing the customer-side VPN device.
- **VPN tunnels:** Two tunnels per AWS Site-to-Site VPN connection.
- **BGP:** Dynamic route exchange.
- **VPC Flow Logs:** Traffic metadata, not packet payload.
- **Traffic Mirroring:** Packet-level traffic copies for inspection.
- **Reachability Analyzer:** Can source A reach destination B?
- **Network Access Analyzer:** Which paths match my defined network access scope?
- **VPN tunnel UP does not guarantee application connectivity.**
- **EC2 VPN appliance:** Disable Source/Destination Check and enable OS IP forwarding.

---

## Interview Answer Framework

For any AWS VPC/VPN connectivity issue, explain your investigation in this order:

1. **Scope:** Identify source, destination, protocol, port and affected subnets.
2. **Tunnel:** Check VPN tunnel and BGP status.
3. **Routing:** Verify forward and return routes on AWS and on-premises.
4. **Security:** Check Security Groups, NACLs and customer firewalls.
5. **Host:** Check OS firewall, listening port and application health.
6. **Evidence:** Use VPC Flow Logs, VPN logs, CloudWatch and packet captures.
7. **Resolution:** Correct the identified issue and test end-to-end connectivity.
8. **Prevention:** Configure redundancy, alarms and periodic failover testing.

**Interview tip:** Avoid saying only “I will check the Security Group.” Explain the complete traffic path, including the return route, stateless NACL behavior, VPN/BGP state and the destination application.

# AWS PrivateLink (VPC Endpoint Service)

## 1. What is AWS PrivateLink?

AWS PrivateLink enables private connectivity between VPCs and supported AWS or third-party services using the AWS network, without requiring public internet access, Internet Gateway, NAT Gateway or VPC Peering.

It allows a service provider to expose a service privately to consumer VPCs.

### Key Components

- **Service Provider:** Owns and exposes the service through an Endpoint Service.
- **Endpoint Service:** Exposes the provider's service, typically through a Network Load Balancer (NLB).
- **Service Consumer:** Connects to the provider service using an Interface VPC Endpoint.
- **Interface Endpoint:** Creates Elastic Network Interfaces (ENIs) with private IP addresses in the consumer VPC.
- **Network Load Balancer:** Receives traffic from the PrivateLink endpoint and forwards it to backend services.

### Architecture

```text
                 AWS Cloud
------------------------------------------------

       Consumer VPC
   ----------------------
   |                    |
   |  Private Subnet    |
   |                    |
   |  EC2 Application   |
   |        |           |
   |        v           |
   |  Interface         |
   |  Endpoint (ENI)    |
   |        |           |
   ----------------------
            |
            | AWS PrivateLink
            |
   ----------------------
   |  Service Provider  |
   |       VPC           |
   |                    |
   |  Network Load      |
   |  Balancer (NLB)    |
   |        |           |
   |        v           |
   |  Private EC2       |
   |  Backend Services  |
   |                    |
   ----------------------

------------------------------------------------
        Private connectivity over AWS network
```

## 2. Important Features

- Provides private connectivity without public internet or NAT Gateway.
- Uses Interface Endpoints with private IP addresses in consumer subnets.
- Provider exposes the service using an Endpoint Service backed by an NLB.
- Consumer initiates connectivity to the provider service (not general two-way VPC connectivity).
- No VPC CIDR overlap requirement for PrivateLink connectivity.
- Supports cross-account service sharing.
- Provider can control which AWS principals are allowed to connect.
- Endpoint policies can restrict access to supported endpoint actions and resources.
- Security Groups can control traffic to the consumer Interface Endpoint ENIs.

## 3. How to Configure AWS PrivateLink?

### Service Provider Side

1. Deploy the application/backend EC2 instances in private subnets.
2. Create a Target Group containing the backend EC2 instances.
3. Create a Network Load Balancer (NLB).
4. Register the backend instances with the NLB Target Group.
5. Verify NLB target health.
6. Navigate to VPC → Endpoint Services.
7. Create an Endpoint Service using the NLB.
8. Configure acceptance requirements if manual connection approval is required.
9. Allow the required consumer AWS account principals.
10. Share the Endpoint Service name with the consumer.

### Service Consumer Side

1. Navigate to VPC → Endpoints.
2. Select Create Endpoint.
3. Choose the Endpoint Services that use NLBs and GWLBs.
4. Enter the provider's Endpoint Service name.
5. Select the consumer VPC.
6. Select private subnets in the required Availability Zones.
7. Associate an appropriate Security Group with the Interface Endpoint.
8. Configure the endpoint policy where applicable.
9. Create the endpoint.
10. If manual acceptance is enabled, the provider must approve the endpoint connection.
11. Verify endpoint status becomes Available.
12. Access the provider service using the endpoint DNS name or configured private DNS name.

## 4. Real-Time Scenario-Based Interview Questions

### Q1. Your organization has a SaaS application hosted in one AWS account. Multiple customers in different AWS accounts need to access the application privately without using the internet. How would you implement this?
https://www.youtube.com/watch?v=fD4Ksj6ByTQ&list=PLnzMSjevC5DLrxG-TfBnIXEzK9JL4WrfJ&index=20 ( AWS PrivateLink Endpoint Service )
**Answer:**

I would use AWS PrivateLink.

**Implementation:**

1. Deploy the SaaS application backend in the service provider VPC.
2. Create a Network Load Balancer in the provider VPC.
3. Register the application backend instances with the NLB Target Group.
4. Create an Endpoint Service using the NLB.
5. Configure allowed principals for the customer AWS accounts.
6. Share the Endpoint Service name with customers.
7. Customers create Interface VPC Endpoints in their respective VPCs. https://www.youtube.com/watch?v=MtahRttZeKw
8. Approve endpoint connection requests if acceptance is required.
9. Customers access the SaaS application through the private endpoint DNS name.

**Benefit:**

Customers can securely access the SaaS application over the AWS network without exposing the application to the public internet.

### Q2. Two AWS VPCs have overlapping CIDR ranges. The application team wants private communication between an application in VPC-A and a service hosted in VPC-B. VPC Peering is not possible. What solution would you recommend?

**Answer:**

I would recommend AWS PrivateLink if the requirement is for consumers in VPC-A to access a specific service hosted in VPC-B.

**Implementation:**

1. Configure an NLB in the service provider VPC.
2. Create an Endpoint Service backed by the NLB.
3. Create an Interface Endpoint in the consumer VPC.
4. Configure endpoint permissions and Security Groups.
5. Verify the endpoint connection and application connectivity.

**Benefit:**

PrivateLink allows private service connectivity without requiring non-overlapping VPC CIDR ranges.

### Q3. An organization has 50 application VPCs. All applications need to access a centralized authentication service hosted in another AWS account. You don't want to establish 50 VPC Peering connections. What would you recommend?

**Answer:**

I would recommend AWS PrivateLink.

**Implementation:**

1. Host the authentication service in a centralized provider VPC.
2. Expose the service through an NLB-backed Endpoint Service.
3. Allow the required consumer AWS accounts.
4. Create Interface Endpoints in the 50 application VPCs.
5. Configure endpoint Security Groups and access policies.
6. Monitor endpoint connections and service availability.

**Benefit:**

Each application VPC accesses only the required authentication service without creating full network connectivity between all VPCs.

### Q4. A consumer VPC has successfully created an Interface Endpoint, but the endpoint connection is showing Pending Acceptance. What should you do?

**Answer:**

The provider has enabled manual acceptance for the Endpoint Service.

**Resolution:**

1. Log in to the service provider AWS account.
2. Navigate to VPC → Endpoint Services.
3. Select the Endpoint Service.
4. Open Endpoint Connections.
5. Identify the pending consumer endpoint request.
6. Accept the connection request.
7. Verify the consumer endpoint status changes to Available.

### Q5. A consumer has successfully created a PrivateLink endpoint, but the application is not reachable. How would you troubleshoot?

**Answer:**

I would troubleshoot layer by layer:

1. Verify Interface Endpoint status is Available.
2. Check whether the provider has accepted the connection.
3. Verify the consumer endpoint Security Group permits the application port.
4. Check provider-side NLB listener configuration.
5. Verify NLB Target Group health.
6. Check backend EC2 Security Groups and application listening ports.
7. Verify application health and backend logs.
8. Check DNS resolution and private DNS configuration.
9. Review VPC Flow Logs where applicable.

**Common causes:** Incorrect Security Group rules, unhealthy NLB targets, wrong listener port, endpoint connection not accepted or DNS resolution issues.

## 5. AWS PrivateLink vs VPC Peering vs Transit Gateway

| Feature | PrivateLink | VPC Peering | Transit Gateway |
|---|---|---|---|
| Connectivity | Service-level | VPC-to-VPC | Network-level hub |
| CIDR overlap | Supported | Not supported | Overlapping CIDRs require careful design; overlapping VPC attachments cannot communicate using conflicting routes |
| Internet required | No | No | No |
| Transitive connectivity | No general transit | No | Yes, subject to routing configuration |
| Main purpose | Private service sharing | Direct VPC communication | Centralized network connectivity |
| Typical use case | SaaS/API access | Two VPCs communicating | Multiple VPCs and on-premises networks |

## 6. Which Problems Does AWS PrivateLink Solve?

1. **Public internet exposure:** Provides private access to services without exposing them through public IP addresses.
2. **Overlapping CIDR ranges:** Allows service connectivity even when consumer and provider VPC CIDRs overlap.
3. **Excessive VPC Peering:** Avoids creating numerous VPC-to-VPC connections when consumers need access to only one service.
4. **Cross-account service sharing:** Allows service providers to expose services to selected AWS accounts.
5. **Network isolation:** Consumers access the specific exposed service instead of gaining general network-level access to the provider VPC.
6. **SaaS connectivity:** Enables SaaS providers to offer private connectivity to customer environments.

## 7. Quick Interview Revision

- AWS PrivateLink = Private service connectivity.
- Provider = Endpoint Service.
- Consumer = Interface VPC Endpoint.
- Endpoint Service = Typically backed by Network Load Balancer.
- Interface Endpoint = ENI with private IP in consumer VPC.
- No public internet or NAT Gateway required.
- Supports cross-account connectivity.
- Overlapping CIDRs are supported.
- No general transitive VPC connectivity.
- Endpoint connection may require provider approval.
- Endpoint Security Groups control traffic to the endpoint ENIs.
- Endpoint policies provide an additional access-control layer.

**Remember:**

VPC Peering connects networks, Transit Gateway connects multiple networks centrally, whereas AWS PrivateLink provides private access to a specific service.

https://www.youtube.com/watch?v=igGqqIhakmI&list=PLnzMSjevC5DLrxG-TfBnIXEzK9JL4WrfJ&index=9&pp=iAQB (AWS VPC Series Ep 1 | CIDR Explained Simply | IP Addressing, Network vs Host & Subnet Mask
)
https://www.youtube.com/watch?v=E-aAnLspKi4&list=PLnzMSjevC5DLrxG-TfBnIXEzK9JL4WrfJ&index=8 (AWS VPC Series Ep 2 | VPC & Subnets Explained | Public vs Private Subnet + Hands-On Demo
)
https://www.youtube.com/watch?v=d0_XAuEqQDM (AWS VPC Series Ep 3 | Route Tables & Internet Gateway Explained | Connect EC2 to Internet)
https://www.youtube.com/watch?v=9VXaQQTueJU&list=PLnzMSjevC5DLrxG-TfBnIXEzK9JL4WrfJ&index=7 (AWS VPC Series Ep 4 | NAT Gateway & Bastion Host Explained | Private EC2 Internet Access + Demo)
https://www.youtube.com/watch?v=pZnpHH6AkqI (AWS VPC Series Ep 5 | NAT Instance Explained | NAT Instance vs NAT Gateway + Hands-On Demo)
https://www.youtube.com/watch?v=JGWoZ8RJDyA (AWS VPC Series Ep 6 | VPC Endpoints Explained | Gateway Endpoint + S3 Hands-On Demo)
https://www.youtube.com/watch?v=MtahRttZeKw (AWS VPC Series Ep 7 | Interface VPC Endpoint Explained | EC2 to SQS Without Internet + Demo)
https://www.youtube.com/watch?v=DFlg8BfZf9o (AWS VPC Series Ep 8 | Security Groups vs NACLs Explained | Stateful vs Stateless + Hands-On Demo)
https://www.youtube.com/watch?v=xrs-EsgWADA (AWS VPC Series Ep 9 | VPC Flow Logs Explained | Troubleshoot Network Traffic + Hands-On Demo)
https://www.youtube.com/watch?v=VQG8148ruiM (AWS VPC Series Ep 10 | Reachability Analyzer Demo | Troubleshoot VPC Networking Issues at Scale)
https://www.youtube.com/watch?v=vMJWnLUGtA8 (AWS VPC Series Ep 11 | Network Access Analyzer | Detect Unintended VPC Peering Access + Demo)
https://www.youtube.com/watch?v=5qL6tCrTnGE&list=PLnzMSjevC5DLrxG-TfBnIXEzK9JL4WrfJ&index=12 (AWS VPC Peering Explained with Hands-On Demo | Complete Beginner Guide)
https://www.youtube.com/watch?v=f_fIGJ26aKE&list=PLnzMSjevC5DLrxG-TfBnIXEzK9JL4WrfJ&index=20 (AWS Site-to-Site VPN Demo | Step-by-Step Setup (Beginner Friendly)
https://www.youtube.com/watch?v=fD4Ksj6ByTQ&list=PLnzMSjevC5DLrxG-TfBnIXEzK9JL4WrfJ&index=20 (AWS PrivateLink Endpoint Service Demo | Step-by-Step Hands-On Tutorial)
