# 02 - Amazon EC2 Auto Scaling (ASG) | Scenario-Based Interview Quick Reference

> **Role:** Experienced AWS Systems Administrator / Cloud Systems Engineer  
> **Focus:** Production operations, troubleshooting, scaling, resilience, Windows workloads, and cost.  
> **Source mapping:** Original Q10, Q11, Q15, Q21, Q55. Q21 and Q55 are consolidated into Q1.  
> **Answer pattern:** Check metrics → isolate cause → implement safely → validate → prevent recurrence.

## Quick concepts

| Term | Interview-ready meaning |
|---|---|
| ASG | Maintains and adjusts a group of EC2 instances. |
| Minimum / desired / maximum | Lower bound / target capacity / upper bound. |
| Launch template | Versioned AMI, instance type, IAM instance profile, security groups, user data and other launch settings. |
| ALB target group | Routes HTTP(S) requests to healthy registered targets. |
| EC2 vs ELB health checks | EC2 checks infrastructure/instance status; ELB checks application endpoint health. Configure ELB health checks for the ASG where appropriate. |
| Target tracking | Adjusts capacity to keep a supported metric near a target (e.g., ASG average CPU 60%). |
| Step scaling | Changes capacity in steps based on CloudWatch alarm thresholds. |
| Scheduled / predictive scaling | Prepares capacity for known schedules / forecast patterns. |
| Instance warm-up | Prevents newly launched instances from distorting scaling decisions while initializing. |
| Lifecycle hook | Pauses launch or termination for initialization, draining, or other controlled work. |
| Warm pool | Maintains pre-initialized instances to reduce scale-out latency. |

## Core scenarios (consolidated from original material)

### Q1. Traffic spikes unexpectedly. How do you configure ASG? (Original Q21 + Q55)

**Answer:** I would place an **Application Load Balancer** in front of an **EC2 Auto Scaling Group** spanning at least two Availability Zones. I would create a launch template, set minimum/desired/maximum capacity, configure target group health checks, and use a metric appropriate to demand such as `ALBRequestCountPerTarget` or ASG average CPU. Target tracking at **60% CPU** is an illustrative starting point, not a universal setting. Load-test, configure warm-up, and retain enough baseline capacity because launching instances takes time.

| Example setting | Value |
|---|---|
| Minimum / desired / maximum | 2 / 2 / 10 instances |
| Scaling policy | Target tracking, 60% average CPU |
| Placement | At least two AZs |
| Traffic routing | ALB → target group → ASG instances |
| Validation | Load test, healthy target count, latency, scaling activities, scale-in behavior |

**Alternative:** For explicit `CPU > 70%` scale-out and `CPU < 30%` scale-in, use appropriately configured alarm-based policies rather than describing those thresholds as target tracking.

**30-second answer:** "I would use an ALB with a Multi-AZ ASG, a versioned launch template, target tracking on a validated demand metric, application health checks, and CloudWatch monitoring. I would test scale-out and scale-in, account for instance warm-up, and keep enough minimum capacity to absorb sudden bursts."

### Q2. EC2 instances have poor performance during high network traffic. What do you do? (Original Q10)

**Answer:** I would correlate CloudWatch `NetworkIn`, `NetworkOut`, CPU, ALB request/latency metrics, and network allowance exceeded metrics where supported. I would check instance bandwidth and packets-per-second limits, ENA driver, application connections, and packet drops with appropriate OS tools. Then I would scale out behind an ALB, choose an instance family with suitable networking, optimize payloads, cache static content with CloudFront, cache frequently accessed data with ElastiCache, and use SQS for asynchronous work. VPC Flow Logs help identify traffic patterns but are not packet captures. **Validate:** latency, errors, throughput, and cost after the change.

### Q3. How do you monitor EC2 and automate remediation? (Original Q11)

**Answer:** Use CloudWatch for CPU, network, disk I/O, and status checks. Install the **CloudWatch Agent** for guest memory and filesystem metrics. Create alarms and notify via SNS. Trigger supported EC2 recovery actions, ASG scaling, or approved Systems Manager Automation/Lambda runbooks. Example: alarm if CPU exceeds 80% for five consecutive one-minute periods, provided one-minute data is available. Test notifications, recovery, and false positives; do not automatically reboot servers for every high-CPU alarm.

### Q4. A legacy Windows application must run on AWS. Can you use ASG? (Original Q15)

**Answer:** Launch compatible Windows Server EC2 instances with a validated AMI, instance sizing, private subnets, security groups, IIS/dependencies, Systems Manager patching, CloudWatch monitoring, backups, and licensing review. **Use ASG and ALB only if the application supports multiple interchangeable instances** and shared state is externalized. If the application is tied to a single machine or local state, first migrate using EC2 or AWS Application Migration Service and design appropriate recovery rather than assuming ASG makes it highly available. Test AD/DNS, startup time, IIS health, deployment, cutover, and rollback.

## Advanced real-world ASG scenarios

### Q5. CPU reaches 90%, but ASG does not scale out. How do you troubleshoot?

1. Inspect **ASG Activity history** and the scaling policy's metric, dimensions, evaluation periods, and alarm state.
2. Check `MaxSize`, desired capacity, suspended scaling processes, cooldown/warm-up, and whether the metric represents the whole group.
3. Check instance launch errors: AMI, launch template, IAM/service-linked role, quotas, AZ capacity, subnet free IPs, and Spot availability.
4. Verify CloudWatch metric freshness and whether a target-tracking policy is already at maximum capacity.
5. Correct the blocker, perform a controlled load test, and confirm healthy registered targets.

**Key point:** High CPU on one instance does not necessarily mean the **group-average** metric crosses its target.

### Q6. ASG launches instances, but they immediately become unhealthy and are replaced. Why?

Check EC2 status checks, target group health-check path/port/protocol/success codes, ALB-to-instance security groups, application startup, user-data logs (`/var/log/cloud-init-output.log` on many Linux AMIs), Windows bootstrap/IIS logs, dependencies, and health-check grace period. Set a realistic grace period without masking genuine failures. Verify instances become **healthy** before accepting production traffic.

### Q7. Traffic spikes faster than instances can boot. How do you prevent outages?

Maintain baseline headroom, use pre-baked AMIs, minimize boot-time package installs, consider **warm pools**, scheduled/predictive scaling for known events, cache with CloudFront/ElastiCache, and queue background jobs with SQS. Scale on early demand indicators rather than waiting only for CPU saturation. Measure instance launch-to-ready time and validate under burst tests.

### Q8. ASG is scaling in and out repeatedly (flapping). What would you change?

Review noisy metrics, target thresholds, instance warm-up, application startup time, scaling activities, and demand cycles. Prefer stable target tracking, tune warm-up, use appropriate metric aggregation, and protect critical long-running work. Do not simply disable scale-in permanently: investigate why capacity oscillates and test the revised policy.

### Q9. Instances are healthy in EC2 but unhealthy behind ALB. Why?

EC2 status checks do **not** validate the HTTP application. Check target group protocol, port, path, matcher, timeouts, listener routing, application process, TLS settings, and SG/NACL rules. Test the health endpoint locally and from the correct network path. Verify ALB target health reasons and application logs.

### Q10. An AZ becomes unavailable. What happens to ASG?

A properly configured multi-AZ ASG attempts to maintain desired capacity in available AZs, subject to capacity, quotas, and subnet availability. The ALB should stop routing to unhealthy targets. Verify remaining capacity, database dependencies, NAT/VPC endpoints, and cross-AZ resilience. **ASG does not guarantee recovery if another AZ lacks capacity.** Run AZ-failure exercises.

### Q11. A new launch template version causes failures. How do you roll back?

Stop the rollout, identify the last known good launch template version, update the ASG to use it, and perform a controlled **instance refresh** or replace affected instances while maintaining minimum healthy capacity. Check user data, AMI, application version, security groups, and IAM instance profile. Monitor ALB health and error rates. Changing the template alone does not update existing instances.

### Q12. How do you patch an ASG without downtime?

Build and test a patched AMI, publish a new launch template version, then use **instance refresh** with suitable minimum healthy percentage and checkpoints. Alternatively patch instances in controlled batches using Systems Manager if the operational model requires it. Ensure application state is externalized, connections drain gracefully, and rollback is possible. Confirm patched instances pass health checks before terminating old ones.

### Q13. Scale-in terminates an instance running a long job. How do you prevent data loss?

Prefer SQS-backed, idempotent workers with visibility timeouts and retries. Use lifecycle hooks to allow graceful shutdown/draining, and instance scale-in protection for specific work when appropriate. Respect lifecycle-hook time limits. Store job progress outside the instance. Test forced termination and duplicate processing.

### Q14. You need zero-downtime application deployment on an ASG. What is your approach?

Use immutable AMIs or a tested deployment mechanism, a new launch template version, instance refresh with healthy-capacity controls, or blue/green ASGs behind separate target groups. Monitor ALB health, application 5xx, and latency; support rollback. Coordinate schema changes for backward compatibility and configure connection draining/deregistration delay.

### Q15. ASG cannot launch instances in one subnet. What do you check?

Check available subnet IP addresses, AZ EC2 capacity, launch template network interface/security group settings, placement constraints, service quotas, and relevant IAM permissions. Review ASG Activity history for the exact failure. Add appropriately sized subnets or adjust AZ placement only after assessing network and resilience implications.

### Q16. How do you use Spot Instances with ASG for cost optimization?

Use a **mixed instances policy** with multiple compatible instance types and suitable allocation strategy; retain On-Demand baseline for critical capacity. Enable capacity rebalancing where appropriate and design workloads to handle Spot interruptions. For stateful or tightly coupled critical services, assess interruption risk carefully. Monitor interruption, replacement, and application health.

### Q17. A scheduled scaling event did not run. What would you inspect?

Check the scheduled action's time zone/UTC interpretation, recurrence, start/end time, ASG min/max/desired values, suspended processes, and Activity history. Confirm no competing automation or policy overrides capacity. Test the schedule before the next production event.

### Q18. ASG capacity increases, but database latency gets worse. What do you do?

The bottleneck moved downstream. Review RDS CPU, connections, slow queries, locks, IOPS/throughput, and replica lag. Optimize queries/indexes, use connection pooling or RDS Proxy where appropriate, add caching, and route read-only traffic to read replicas when supported. Control concurrency; adding EC2 instances alone may amplify database load.

### Q19. How would you set capacity for a predictable festival-sale traffic surge?

Use historical request rate, concurrency, response-time SLOs, and load-test results. Pre-scale with scheduled scaling or predictive scaling where suitable, ensure database/cache capacity, check EC2 quotas and AZ capacity, and retain rollback plans. Monitor requests per target, target response time, 5xx errors, and queue depth. After the event, scale in safely and review cost.

### Q20. How would you investigate ASG costs increasing unexpectedly?

Check desired versus actual instance counts, scaling activities, traffic and CPU trends, launch template instance types, On-Demand/Spot mix, EBS charges, cross-AZ data transfer, and ALB/NAT costs. Use Cost Explorer, Budgets, and tagging. Confirm whether increased capacity was justified before lowering minimums or max capacity.

### Q21. What if an ASG keeps replacing Windows instances after startup?

Inspect Windows Event Viewer, EC2Launch logs, IIS application pool startup, domain join/DNS, certificate binding, SSM connectivity, target health, and health-check grace period. Windows bootstrap and domain operations can take longer than Linux initialization. Bake prerequisites into a tested AMI and ensure health checks reflect actual readiness.

### Q22. How do you safely retire instances during scale-in?

Use ALB target deregistration delay and graceful application shutdown; use lifecycle hooks for cleanup where needed. For stateful workloads, move sessions and files to shared managed services. Monitor in-flight requests and ensure the termination hook eventually completes. Avoid storing unique production data on disposable ASG instance disks.

## ASG vs related services

| Question | Short answer |
|---|---|
| ASG vs ALB? | ASG manages **instance count and replacement**; ALB distributes **requests**. |
| Scale out vs scale up? | Add instances vs use larger instances. |
| EC2 health vs ELB health? | Instance reachability vs configured application endpoint checks. |
| Target tracking vs step scaling? | Maintain metric target vs threshold-based capacity steps. |
| Scheduled vs predictive? | Fixed planned schedule vs forecast from historical usage. |
| Launch template vs AMI? | Launch configuration blueprint vs machine image. |
| ASG vs Multi-AZ RDS? | Application compute availability vs managed database availability. |
| Warm pool vs minimum capacity? | Pre-initialized spare instances vs actively maintained baseline. |

## Production troubleshooting checklist

1. **Impact:** 5xx errors, latency, request rate, unhealthy targets, affected AZs.
2. **Scaling:** ASG desired/in-service/pending/terminating counts, scaling activities, policies, warm-up, max size.
3. **Launch:** AMI/template version, IAM, quotas, EC2 capacity, subnet IPs, Spot interruptions.
4. **Health:** ALB target health reason, health path, application readiness, grace period.
5. **Host:** CPU, memory agent metrics, network allowances, disk, application/service logs.
6. **Dependencies:** RDS, cache, DNS, secrets, downstream API, SQS backlog.
7. **Recovery:** Roll back, add safe capacity, fix configuration, verify end-user transactions.
8. **Prevention:** Alert tuning, capacity planning, runbook, load/failover tests.

## Useful AWS CLI (read-only examples)

```bash
# Replace placeholders and verify the AWS account/Region first.
aws sts get-caller-identity
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names <asg-name> --region <region>
aws autoscaling describe-scaling-activities --auto-scaling-group-name <asg-name> --max-items 20 --region <region>
aws autoscaling describe-policies --auto-scaling-group-name <asg-name> --region <region>
aws autoscaling describe-scheduled-actions --auto-scaling-group-name <asg-name> --region <region>
aws elbv2 describe-target-health --target-group-arn <target-group-arn> --region <region>
aws ec2 describe-instance-status --instance-ids <instance-id> --include-all-instances --region <region>
aws ec2 describe-subnets --subnet-ids <subnet-id> --region <region>
```

## Final 60-second revision

- **Architecture:** Multi-AZ ASG + ALB + versioned launch template + application health checks.
- **Scaling:** Min/desired/max, target tracking, step/scheduled/predictive, warm-up and warm pools.
- **Troubleshooting:** Activity history → CloudWatch metric → launch errors → target health → OS/app/dependencies.
- **Deployments:** Immutable AMI + instance refresh or blue/green + rollback.
- **Operations:** CloudWatch Agent, SNS, Systems Manager, graceful draining, patching.
- **Resilience:** No local-only state, capacity in surviving AZs, test failures.
- **Cost:** Right-size, scale in, mixed On-Demand/Spot where safe, monitor spend.

> **Senior interview line:** "I don't assume Auto Scaling fixes every performance issue. I identify the bottleneck, select the correct scaling metric, verify launch and health-check behavior, test failure modes, and ensure downstream dependencies can handle the increased capacity."
