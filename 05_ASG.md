# 02 – EC2 and Auto Scaling (ASG)

> **Interview quick reference | AWS SysAdmin / Systems Engineer**
>
> Focus: EC2 performance, CloudWatch monitoring, Auto Scaling Groups, scaling policies, high availability, and real-time troubleshooting.

## 1. EC2 Performance and High Network Traffic

### Q10. EC2 instances are experiencing performance issues due to high network traffic. How would you troubleshoot and mitigate this?

**Answer:**

I would first identify whether the bottleneck is at the EC2 instance, application, or network layer.

1. **Check CloudWatch metrics:** Review `NetworkIn`, `NetworkOut`, CPU utilization, status checks, and application latency. Use the CloudWatch Agent for OS-level metrics such as memory and filesystem usage.
2. **Check instance limits:** Verify the instance type's network bandwidth and packet-per-second capabilities. Check whether the workload is reaching its network performance limits.
3. **Check the operating system:** Review interface errors/drops, connection counts, and application logs.

   ```bash
   sar -n DEV 1 5
   ss -s
   ip -s link
   ```

4. **Scale horizontally:** Place instances behind an Application Load Balancer (ALB) and configure an Auto Scaling Group (ASG) across multiple Availability Zones.
5. **Optimize traffic:** Use CloudFront for static content, ElastiCache for frequently accessed data, and SQS to buffer asynchronous workloads.
6. **Validate:** Load-test the changes and monitor latency, throughput, errors, and cost.

If the instance is constrained by network performance, I would consider a larger instance type with suitable network performance and ENA support. I would use VPC Flow Logs for traffic-pattern analysis where required.

**Key point:** Do not immediately increase instance size. First establish whether the bottleneck is instance bandwidth, packet rate, application design, or downstream services.

---

## 2. CloudWatch Monitoring and Automated Actions

### Q11. How would you monitor EC2 performance and automate actions when metrics cross a threshold?

**Answer:**

I would use Amazon CloudWatch for monitoring, alarms, dashboards, notifications, and automated remediation.

1. Monitor native EC2 metrics such as CPU utilization, network traffic, disk read/write activity, and status checks.
2. Install the CloudWatch Agent for memory utilization, filesystem usage, and other OS-level metrics. These are not available as standard EC2 metrics by default.
3. Create CloudWatch alarms with suitable thresholds and evaluation periods.
4. Send notifications through Amazon SNS.
5. Configure automated actions where appropriate:
   - EC2 Auto Scaling policies to add or remove capacity.
   - EC2 automatic recovery for supported instance/system status-check failures.
   - AWS Systems Manager Automation or Lambda for approved remediation tasks.
6. Build CloudWatch dashboards and test alarms and actions before relying on them in production.

**Example:** If average CPU utilization remains above 80% for five consecutive one-minute periods, an alarm can notify the operations team or support an ASG scaling policy.

**Important:** A CloudWatch alarm does not automatically scale an ASG unless it is connected to a scaling policy or the policy uses the relevant metric.

---

## 3. EC2 Auto Scaling – Core Concepts

### Q21 / Q55. Application traffic suddenly increases or follows unpredictable patterns. How would you automatically adjust EC2 capacity?

**Answer:**

I would deploy an EC2 Auto Scaling Group across multiple Availability Zones and attach it to an Application Load Balancer.

The ASG maintains the required number of EC2 instances and adjusts capacity based on scaling policies.

| Setting | Example |
|---|---:|
| Minimum capacity | 2 |
| Desired capacity | 2 |
| Maximum capacity | 10 |
| Scaling policy | Target tracking |
| Target metric | Average CPU utilization |
| Example target | 60% |

**How it works:**

1. During normal traffic, the ASG maintains the desired capacity of two instances.
2. When demand increases and the scaling metric exceeds the target, the ASG launches additional instances.
3. New instances are registered with the ALB and receive traffic after passing the configured health checks.
4. When demand decreases, the ASG scales in while respecting the minimum capacity.
5. CloudWatch metrics and alarms help monitor scaling activity and application health.

**Important components:**

- **Auto Scaling Group:** Maintains and adjusts EC2 capacity.
- **Launch Template:** Defines the AMI, instance type, security groups, IAM instance profile, storage, user data, and other launch settings.
- **Scaling policy:** Defines when and how capacity changes.
- **CloudWatch:** Supplies metrics and alarms used by scaling policies.
- **ALB:** Distributes application traffic across healthy targets.
- **Multiple AZs:** Improve availability and distribute capacity.

**Interview note:** Target tracking is usually a good starting point for demand-driven scaling. Select a metric that reflects actual workload demand, not CPU by default.

---

## 4. Scaling Policy Types

| Policy | Use case |
|---|---|
| Target tracking | Maintain a metric near a target, such as average CPU at 60% or ALB requests per target. |
| Step scaling | Add or remove different amounts of capacity depending on how far a CloudWatch alarm breaches its threshold. |
| Simple scaling | Scale based on a single alarm adjustment; generally less preferred than target tracking or step scaling for dynamic workloads. |
| Scheduled scaling | Increase or decrease capacity at known times, such as business hours or batch windows. |
| Predictive scaling | Use historical load patterns to forecast future demand and provision capacity ahead of time. |

**Example – Target tracking:** Maintain average CPU utilization around 60%. Auto Scaling adjusts the number of instances as demand changes.

**Example – Step scaling:**

- CPU above 70%: add 2 instances.
- CPU above 85%: add 4 instances.
- CPU below the scale-in threshold: reduce capacity according to the configured policy.

**Important:** Configure scale-in behavior carefully. Aggressive scale-in can remove capacity too quickly and affect application availability.

---

## 5. Real-Time ASG Scenarios and Answers

### Q1. ASG is not launching new EC2 instances even though CPU utilization is high. What would you check?

**Answer:**

I would troubleshoot the scaling decision and the instance launch process.

1. Check the ASG's current, desired, minimum, and maximum capacity.
2. Verify that the scaling policy is attached and enabled.
3. Check the CloudWatch metric, alarm state, evaluation periods, and whether the metric is actually breaching the configured threshold.
4. Review ASG **Activity history** for launch failures or scaling restrictions.
5. Check whether the ASG has reached its maximum capacity.
6. Verify launch template configuration: AMI, instance type, subnet/AZ, security groups, IAM instance profile, and user data.
7. Check EC2 service quotas, available subnet IP addresses, instance-type availability, and capacity constraints.
8. Review service-linked role permissions and any relevant launch-template or KMS permissions.

**Useful command:**

```bash
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name my-asg \
  --max-items 20
```

**Likely causes:** Maximum capacity reached, alarm not breaching, invalid launch template, insufficient subnet IPs, EC2 quota, or unavailable instance capacity.

### Q2. ASG launches instances, but they are terminated shortly afterward. How would you investigate?

**Answer:**

I would check the ASG Activity history and instance health-check reason first.

1. Check whether EC2 status checks are failing.
2. Check whether the ALB target group reports the instance as unhealthy.
3. Verify the target group health-check path, port, protocol, success codes, and timeout settings.
4. Confirm that the application starts successfully and listens on the expected port.
5. Review user data/cloud-init logs and application startup logs.
6. Check security groups and NACLs between the ALB and EC2 instances.
7. Verify the ASG health-check type and health-check grace period.
8. Correct the root cause and validate with a replacement instance.

**Useful commands:**

```bash
sudo tail -n 100 /var/log/cloud-init-output.log
sudo systemctl status <application-service>
sudo ss -lntp
```

**Important:** Increasing the health-check grace period may help when an application legitimately needs more startup time, but it does not fix a failed application or incorrect health-check configuration.

### Q3. EC2 instances are healthy in EC2, but the ALB marks them unhealthy. What could be wrong?

**Answer:**

EC2 status checks confirm infrastructure health; ALB health checks verify application reachability.

I would check:

- Target group health-check path, port, protocol, and expected response code.
- Whether the application is running and listening on the configured port.
- Whether the application binds to the instance interface rather than only `127.0.0.1`.
- EC2 security group inbound rules allowing traffic from the ALB security group.
- NACL rules allowing the required traffic and return traffic.
- Application response time and health-check timeout.
- Host firewall rules, reverse-proxy configuration, and application logs.

I would use the ALB target group's **Health status details** to identify the specific failure reason.

### Q4. ASG keeps launching and terminating instances repeatedly. How would you stop this scaling loop?

**Answer:**

I would identify whether the loop is caused by scaling-policy oscillation or failed instance health checks.

1. Review ASG Activity history and CloudWatch alarm history.
2. Check whether CPU or request metrics fluctuate around the scaling threshold.
3. Review target tracking settings, cooldown/warmup, and scale-in behavior.
4. Check whether newly launched instances are failing ALB or EC2 health checks.
5. Verify application startup time and user data execution.
6. Use an appropriate instance warmup period and avoid overly aggressive scale-in.
7. Fix the underlying application or health-check issue before changing thresholds.

**Key point:** A longer warmup can reduce premature scaling decisions, but it should reflect the real application initialization time.

### Q5. Traffic increases suddenly, but new EC2 instances take several minutes to become ready. How would you reduce scale-out delay?

**Answer:**

I would identify which part of provisioning takes the most time: EC2 launch, OS boot, package installation, application deployment, or application initialization.

Possible improvements:

- Build a pre-baked AMI with required packages and application dependencies.
- Reduce lengthy user data scripts and move configuration to an efficient bootstrap process.
- Use an ASG **Warm Pool** to keep pre-initialized instances ready for use.
- Use scheduled or predictive scaling if traffic patterns are known in advance.
- Configure appropriate ALB health checks and instance warmup.

A warm pool is particularly useful when instances have long initialization times and demand can increase faster than new instances can be prepared.

### Q6. How would you deploy a new AMI or application version to all instances in an ASG without major downtime?

**Answer:**

I would use a new Launch Template version and perform an **Instance Refresh**.

1. Create and test the new AMI or application version.
2. Create a new Launch Template version referencing the updated configuration.
3. Update the ASG to use the new version.
4. Start an Instance Refresh with suitable minimum and maximum healthy percentages.
5. Monitor replacement instances, ALB health checks, application metrics, and refresh progress.
6. Use checkpoints or bake time where appropriate to validate the rollout.
7. If the rollout fails, stop or roll back the deployment by restoring the previous known-good Launch Template configuration and refreshing again.

**Important:** Instance Refresh replaces existing instances gradually according to its settings. Test the rollout and ensure sufficient spare capacity and subnet IP addresses.

### Q7. One Availability Zone becomes unavailable. How does ASG maintain availability?

**Answer:**

I would configure the ASG to use subnets in multiple Availability Zones.

- ASG distributes instances across the configured AZs.
- If an instance becomes unhealthy, ASG attempts to replace it.
- During an AZ disruption, Auto Scaling can launch replacement capacity in other enabled AZs when capacity and subnet resources are available.
- ALB distributes traffic to healthy targets in available AZs.

I would also verify that the remaining AZs have enough subnet IP addresses, EC2 quota, and instance capacity to handle the workload.

**Important:** Multi-AZ configuration improves resilience, but it does not guarantee sufficient failover capacity unless it is planned and tested.

### Q8. ASG is scaling out, but the application is still overloaded. What would you investigate?

**Answer:**

I would verify that additional instances are actually improving the bottleneck.

1. Check whether the ALB is registering the new instances as healthy targets.
2. Review request count per target, target response time, HTTP 5xx errors, and connection metrics.
3. Check whether traffic is distributed evenly.
4. Identify downstream bottlenecks such as RDS connections, database CPU, cache misses, or external API limits.
5. Check whether the application has a shared-state or session-management dependency that prevents horizontal scaling.
6. Review whether the scaling metric reflects the actual bottleneck.

If the database is the bottleneck, adding more application instances may increase database load rather than improve performance. I would address the constrained downstream component as well.

### Q9. How do you ensure that an ASG does not terminate an instance while an administrator is troubleshooting it?

**Answer:**

I would put the instance into **Standby** state before performing maintenance.

- Standby removes the instance from normal service and can optionally decrement desired capacity.
- The instance remains part of the ASG but is not an in-service instance.
- After troubleshooting, I would return it to service and verify its health.

For a temporary protection against scale-in, I could also use **Instance Scale-In Protection**. However, scale-in protection does not prevent replacement due to all health-related or other termination events.

### Q10. An application stores session data or uploaded files on the EC2 instance. Is it safe to use ASG?

**Answer:**

Not without changing the design. ASG instances can be terminated and replaced at any time.

I would move shared or persistent data outside the instance:

- Session state: ElastiCache or another shared session store.
- Uploaded files: Amazon S3.
- Shared file access: Amazon EFS where the application requires a shared filesystem.
- Database data: Amazon RDS or another managed database service.

I would keep EC2 instances as stateless and replaceable as possible.

**Key point:** Do not depend on the local root volume or instance store for data that must survive instance replacement.

### Q11. How would you prevent an ASG from terminating an instance before it completes a critical shutdown task?

**Answer:**

I would configure an **ASG termination lifecycle hook**.

For example, before termination, the instance can:

- Stop accepting new application work.
- Drain active connections or finish in-flight jobs.
- Upload logs or application state to a durable location.
- Send a completion notification.

The lifecycle hook places the instance in a wait state while the action runs. I would complete the lifecycle action when the task finishes and configure a suitable timeout and default result.

**Important:** A lifecycle hook provides time for custom actions; it does not guarantee that an instance can never be interrupted or terminated.

### Q12. How would you handle long-running background jobs when ASG scales in?

**Answer:**

I would avoid terminating an instance while it is processing work.

- Use an SQS queue to distribute background jobs.
- Configure workers to acknowledge/delete messages only after successful processing.
- Use a termination lifecycle hook to stop accepting new work and allow active jobs to complete, within a controlled timeout.
- Make job processing idempotent so that a retried message does not cause duplicate effects.
- Configure visibility timeout and retry/dead-letter handling appropriately.

For workloads that cannot safely stop within the termination window, I would redesign the job processing or use a separate worker scaling strategy.

### Q13. What is the difference between EC2 health checks and ELB health checks in an ASG?

| Health check type | What it checks |
|---|---|
| EC2 | Instance and underlying infrastructure status, including EC2 system/instance status checks. |
| ELB | Whether the registered target passes the load balancer's configured application health check. |

**Answer:**

EC2 health checks may show an instance as healthy even when its application is unavailable. For an application behind an ALB, I would generally enable ELB health checks in the ASG so that an instance failing the target group's health check can be replaced.

I would configure the health-check grace period to allow enough time for application initialization and verify that the health-check endpoint accurately represents application readiness.

### Q14. How do you make sure an ASG does not scale in too aggressively during a short traffic reduction?

**Answer:**

I would review the scaling policy and its timing behavior.

- Use target tracking or step scaling with suitable thresholds.
- Configure instance warmup so new instances are not treated as fully initialized too early.
- Use appropriate CloudWatch metric periods and evaluation settings.
- Review scale-in behavior and any configured instance scale-in protection.
- Use scheduled scaling if predictable traffic patterns exist.

The objective is to avoid reacting to short-lived metric fluctuations while still reducing unnecessary capacity when demand genuinely decreases.

### Q15. What happens if the ASG reaches its maximum capacity?

**Answer:**

The ASG cannot scale beyond its configured maximum capacity through its normal scaling policies.

I would:

1. Confirm that the workload genuinely requires additional capacity.
2. Check whether the maximum is an intentional cost or safety limit.
3. Review EC2 quotas, instance availability, subnet IP capacity, and downstream service limits.
4. Increase the ASG maximum only after capacity and cost-impact review.
5. Consider application optimization, caching, queueing, or a larger instance type if horizontal scaling is not sufficient.

### Q16. How would you scale an application based on request volume rather than CPU?

**Answer:**

I would use an application-relevant metric, such as **ALB RequestCountPerTarget**, with a target tracking scaling policy where supported.

This is useful when request volume is a better indicator of workload than CPU utilization. I would select a target based on load testing and application performance, then monitor latency, errors, and downstream capacity to validate the policy.

### Q17. How do you run a scheduled workload that needs more EC2 instances only during business hours?

**Answer:**

I would use scheduled scaling.

For example:

- Increase desired/minimum capacity before business hours.
- Reduce capacity after business hours.
- Keep maximum capacity high enough for unexpected demand.
- Retain dynamic scaling policies to handle traffic outside the expected pattern.

I would use the appropriate time zone and test the schedule, especially around daylight-saving changes where relevant.

### Q18. How do you use Spot Instances in an ASG while maintaining application availability?

**Answer:**

I would use a **Mixed Instances Policy** with a combination of On-Demand and Spot capacity.

- Keep sufficient baseline capacity on On-Demand instances.
- Use multiple suitable instance types and Availability Zones.
- Select an appropriate Spot allocation strategy.
- Enable Capacity Rebalancing so the ASG can proactively replace Spot Instances that receive a rebalance recommendation.
- Ensure the application can tolerate instance interruption and that work is not tied to one instance.

Spot capacity should be used only where the workload can tolerate interruption.

### Q19. What is a lifecycle hook, and when would you use it?

**Answer:**

A lifecycle hook pauses an ASG instance during a launch or termination transition so that a custom action can be completed.

**Launch use cases:**

- Complete application bootstrap.
- Register the instance with an external system.
- Perform configuration checks before allowing it into service.

**Termination use cases:**

- Drain connections.
- Finish background jobs.
- Upload logs.
- Deregister the instance from an external system.

Lifecycle hooks can integrate with EventBridge, SNS, SQS, or Lambda-based workflows. I would configure heartbeat timeouts and default results carefully.

### Q20. What is the difference between a Launch Template and an Auto Scaling Group?

| Component | Responsibility |
|---|---|
| Launch Template | Defines how an EC2 instance is launched: AMI, instance type, networking, storage, IAM profile, user data, and related settings. |
| Auto Scaling Group | Defines how many instances should run, where they run, and how capacity is maintained and scaled. |

**Answer:** The Launch Template defines the instance configuration; the ASG manages the fleet and its capacity.

### Q21. An ASG instance is unhealthy, but you need to investigate it before replacement. What would you do?

**Answer:**

I would use Standby mode to temporarily remove the instance from service and prevent normal ASG health-check replacement while troubleshooting.

I would then inspect system logs, application logs, status checks, and configuration. If necessary, I would create an AMI or snapshot for forensic analysis, subject to the incident process.

After fixing the issue, I would return the instance to service or replace it with a corrected image. I would avoid suspending ASG processes unless there is a specific operational reason and a controlled recovery plan.

### Q22. How do you troubleshoot an ASG that reports insufficient capacity or launch failures in one AZ?

**Answer:**

I would check:

- ASG Activity history and EC2 launch failure messages.
- Whether the selected instance type is available in that AZ.
- Subnet free IP addresses.
- EC2 vCPU and instance quotas.
- Launch Template compatibility and AMI availability.
- Capacity reservations or purchase options, if used.

I would consider enabling additional suitable instance types and Availability Zones, using a Mixed Instances Policy where appropriate, and ensuring that the application can run on the selected alternatives.

### Q23. What is the difference between instance warmup, health-check grace period, and cooldown?

| Setting | Purpose |
|---|---|
| Health-check grace period | Gives a newly launched instance time before ASG acts on failing health checks. |
| Default instance warmup | Gives a new instance time to initialize before it contributes to aggregated ASG metrics and further scaling decisions. |
| Cooldown | A delay associated primarily with simple scaling policies to allow a scaling activity to take effect before another scaling action. |

**Answer:**

These settings solve different problems. I would not use them interchangeably. For target tracking and step scaling, I would configure the default instance warmup appropriately and use the health-check grace period based on actual application startup time.

### Q24. How would you replace old or potentially compromised instances across an ASG?

**Answer:**

I would create a new hardened AMI and update the Launch Template to a new version. Then I would use Instance Refresh to replace existing instances gradually.

I would validate the new AMI, security controls, application health, and monitoring before rollout. For a security incident, I would also follow the incident-response process, rotate affected credentials, review logs, and preserve evidence where required.

### Q25. What happens if someone manually terminates an EC2 instance that belongs to an ASG?

**Answer:**

The ASG detects that the group has fewer healthy in-service instances than its desired capacity and normally launches a replacement instance, subject to the group's configuration and available capacity.

I would check Activity history to confirm the replacement and verify that the new instance passes EC2 and load-balancer health checks.

**Important:** Manually terminating an ASG-managed instance is not the same as reducing desired capacity. To permanently reduce capacity, update the ASG's desired capacity or scaling configuration.

---

## 6. Windows Workloads on AWS

### Q15. A legacy application requires Windows Server. How would you run it on AWS?

**Answer:**

I would use Amazon EC2 Windows instances when the application requires OS-level control or depends on legacy Windows configuration.

**Implementation:**

1. Select a compatible Windows Server AMI.
2. Choose an instance type based on CPU, memory, and application requirements.
3. Place instances in private subnets and allow only required traffic through security groups.
4. Install application dependencies and configure IIS or other required Windows services.
5. Use an ALB and a multi-AZ ASG if the application supports horizontal scaling and can run on multiple instances.
6. Use Systems Manager for administration and patching, and CloudWatch for monitoring.
7. Validate application compatibility, licensing, backups, performance, and disaster recovery before production cutover.

| AWS service | When to use |
|---|---|
| Amazon EC2 Windows | Full control over Windows Server and legacy application dependencies. |
| Elastic Beanstalk | Managed deployment for supported application platforms and configurations. |
| Amazon ECS with Windows containers | When the application can run in supported Windows containers. |
| AWS Application Migration Service | Rehost existing on-premises Windows servers to AWS with minimal changes. |

**Follow-up:** The application depends on a specific Windows Server configuration and cannot be containerized. What would you do?

**Answer:** I would migrate it to a compatible EC2 Windows instance, using a suitable AMI or AWS Application Migration Service. I would preserve dependencies, validate in staging, plan cutover and rollback, and verify licensing and support requirements.

**Key point:** EC2 Windows is generally appropriate when a legacy application needs full operating-system control.

---

## 7. Essential ASG CLI Commands

### Describe an Auto Scaling Group

```bash
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names my-asg
```

### View scaling activities

```bash
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name my-asg \
  --max-items 20
```

### Describe scaling policies

```bash
aws autoscaling describe-policies \
  --auto-scaling-group-name my-asg
```

### Update desired capacity

```bash
aws autoscaling set-desired-capacity \
  --auto-scaling-group-name my-asg \
  --desired-capacity 4
```

### Update minimum, desired, and maximum capacity

```bash
aws autoscaling update-auto-scaling-group \
  --auto-scaling-group-name my-asg \
  --min-size 2 \
  --desired-capacity 4 \
  --max-size 10
```

### Suspend or resume ASG processes

```bash
aws autoscaling suspend-processes \
  --auto-scaling-group-name my-asg \
  --scaling-processes HealthCheck ReplaceUnhealthy
```

```bash
aws autoscaling resume-processes \
  --auto-scaling-group-name my-asg
```

> **Caution:** Suspending ASG processes can prevent normal health management or scaling. Use only for a controlled maintenance or troubleshooting activity, and resume them promptly.

### Start an instance refresh

```bash
aws autoscaling start-instance-refresh \
  --auto-scaling-group-name my-asg
```

### Put an instance into Standby

```bash
aws autoscaling enter-standby \
  --instance-ids i-0123456789abcdef0 \
  --auto-scaling-group-name my-asg \
  --should-decrement-desired-capacity
```

### Return an instance to service

```bash
aws autoscaling exit-standby \
  --instance-ids i-0123456789abcdef0 \
  --auto-scaling-group-name my-asg
```

---

## 8. Quick Interview Revision

| Topic | Remember |
|---|---|
| ASG | Maintains desired EC2 capacity and replaces unhealthy instances. |
| Minimum capacity | Lowest number of instances ASG should maintain. |
| Desired capacity | Target number of instances ASG should maintain. |
| Maximum capacity | Upper limit for normal ASG scaling. |
| Launch Template | Defines EC2 launch configuration. |
| Target tracking | Maintains a target metric. |
| Step scaling | Different capacity changes for different alarm breach levels. |
| Scheduled scaling | Scales at known times. |
| Predictive scaling | Forecasts demand using historical patterns. |
| Health-check grace period | Allows time for new instances to initialize before health-check replacement decisions. |
| Instance warmup | Allows new instances to initialize before contributing to scaling metrics. |
| Lifecycle hook | Runs custom actions during launch or termination transitions. |
| Instance Refresh | Gradually replaces ASG instances after a configuration/image update. |
| Warm Pool | Keeps pre-initialized instances ready to reduce scale-out delay. |
| Standby | Temporarily takes an instance out of service for maintenance. |
| Scale-in protection | Protects selected instances from normal scale-in termination. |
| Mixed Instances Policy | Uses multiple instance types and purchase options, such as On-Demand and Spot. |
| Capacity Rebalancing | Helps replace Spot instances at elevated interruption risk. |
| ALB | Distributes application traffic to healthy targets. |
| CloudWatch | Provides metrics, alarms, and scaling inputs. |

## 9. Experienced-Candidate Answer Framework

When answering an ASG production scenario, structure the response in this order:

1. **Identify the symptom:** Is it a scaling issue, launch failure, health-check failure, application bottleneck, or AZ problem?
2. **Check evidence:** Review CloudWatch metrics, ASG Activity history, EC2 status checks, ALB target health, and application/OS logs.
3. **Find the root cause:** Check scaling policy, Launch Template, IAM permissions, quotas, subnet IPs, instance capacity, and application dependencies.
4. **Mitigate safely:** Restore healthy capacity, adjust configuration, or roll back the last change without breaching availability requirements.
5. **Prevent recurrence:** Add appropriate alarms, improve AMIs and bootstrap, test scaling, document the runbook, and review capacity limits.

**Strong interview closing statement:**

"I would not treat Auto Scaling as just adding more EC2 instances. I would verify that the scaling metric represents actual demand, new instances become application-ready, the load balancer routes traffic correctly, downstream services can handle the increased load, and scale-in does not interrupt active work."

---

## 10. Official AWS Documentation

- [Amazon EC2 Auto Scaling – User Guide](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Dynamic scaling policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-simple-step.html)
- [Target tracking scaling policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html)
- [Health checks for an Auto Scaling Group](https://docs.aws.amazon.com/autoscaling/ec2/userguide/health-checks-overview.html)
- [Lifecycle hooks](https://docs.aws.amazon.com/autoscaling/ec2/userguide/lifecycle-hooks.html)
- [Instance Refresh](https://docs.aws.amazon.com/autoscaling/ec2/userguide/instance-refresh-overview.html)
- [Warm Pools](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-warm-pools.html)
- [Capacity Rebalancing](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-capacity-rebalancing.html)
- [Termination policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-instance-termination.html)
