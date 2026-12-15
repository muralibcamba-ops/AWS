# 02 EC2 and Auto Scaling

Original question numbers: Q10, Q11, Q15, Q21, Q55

<!-- Original question number: 10 -->
		10. Your EC2 instances are experiencing performance issues due to high network traffic. How can you mitigate this?
		    If my EC2 instances were experiencing performance issues due to high network traffic, I would first use Amazon CloudWatch to analyze network-in and network-out metrics, CPU utilization, packet drops where measurable, and application latency to identify the bottleneck.
			First, I would check whether the instance is reaching its network bandwidth or packet-per-second limits. I would verify the EC2 instance type and its network performance specifications. If necessary, I would upgrade to an instance type with higher network bandwidth and enhanced networking support, such as ENA.
			Second, I would use an Application Load Balancer to distribute incoming traffic across multiple healthy EC2 instances and configure an Auto Scaling Group to handle traffic spikes.
			Third, I would reduce unnecessary network traffic by using Amazon CloudFront to cache static content and Amazon ElastiCache to reduce repeated database requests. I would also optimize application connections, payload sizes, and database queries.
			If the application generates large amounts of asynchronous traffic, I would use Amazon SQS to buffer background workloads and process them at a controlled rate.
			Finally, I would monitor the results using CloudWatch dashboards and alarms, perform load testing, and consider VPC Flow Logs or packet-level diagnostics if I needed to investigate traffic patterns further.
			My objective would be to identify the root cause, improve network throughput, reduce latency, and maintain application availability without unnecessarily increasing infrastructure costs.

<!-- Original question number: 11 -->
		11. You want to monitor the performance of your EC2 instances and set up automated actions based on metrics. How can you achieve this?
		     I would use Amazon CloudWatch to monitor EC2 instance performance, configure alarms based on metrics, and trigger automated actions when predefined thresholds are breached.
			 First, I would monitor metrics such as CPU utilization, network traffic, disk I/O, and EC2 status checks using CloudWatch. For operating system-level metrics such as memory utilization and filesystem usage, I would install and configure the CloudWatch Agent.
			 Next, I would create CloudWatch alarms with appropriate thresholds. For example, if CPU utilization remains above 80% for five consecutive one-minute periods, the alarm would transition to the ALARM state.
			 I would integrate CloudWatch Alarms with Amazon SNS to notify the operations team by email. For automated remediation, I could configure an EC2 recovery action for supported instance failures, trigger Auto Scaling policies to add instances when demand increases, or invoke AWS Lambda or Systems Manager Automation for predefined remediation workflows.
			 I would also configure CloudWatch dashboards to visualize performance trends and maintain alarm history for troubleshooting.
			 Finally, I would test the alarms and automated actions to ensure they work correctly and do not trigger unnecessary scaling or recovery operations.
			 This approach enables proactive monitoring, faster incident response, improved availability, and reduced manual operational effort.

<!-- Original question number: 15 -->
		15. Your company has a legacy application that requires Windows Server. How can you run Windows workloads on AWS?
		    I would use Amazon EC2 Windows instances to run the legacy application on AWS. EC2 supports Windows Server AMIs, allowing us to launch Windows virtual machines and configure them to meet the application's operating system, software, and compatibility requirements.
			How I would implement it
			 1. Choose a Windows Server AMI: Select a compatible Windows Server version based on the application's requirements.
			 2. Launch EC2 instances: Choose the appropriate instance type, CPU, memory, and storage.
			 3. Configure networking: Place instances in private subnets within a VPC and allow only the required traffic through security groups.
			 4. Install and configure the application: Install application dependencies, configure IIS or other required Windows services, and migrate application data.
			 5. Configure high availability: Use an Application Load Balancer where appropriate and an Auto Scaling group across multiple Availability Zones if the application supports horizontal scaling.
			 6. Monitor and secure: Use Amazon CloudWatch for monitoring, AWS Systems Manager for administration and patching, and IAM for access control.
			 7. Validate compatibility: Test application functionality, performance, licensing, backups, and disaster recovery before production migration.
			Other AWS options
			AWS service	When to use it
			Amazon EC2	Full control over Windows Server and legacy application dependencies.
			AWS Elastic Beanstalk	Simplified deployment for supported Windows application platforms, such as IIS-hosted .NET applications.
			Amazon ECS with Windows containers	When the application can run in supported Windows containers.
			AWS Application Migration Service	To migrate existing Windows servers from on-premises environments to AWS with minimal changes.
			Scenario-based follow-up
			Interviewer: The legacy application depends on a specific Windows Server configuration and cannot be containerized. What would you do?
			Answer: I would migrate it to an EC2 Windows instance using a compatible AMI or AWS Application Migration Service. I would preserve required application dependencies, configure networking and security, test the application in a staging environment, and plan cutover and rollback. I would also verify Windows Server licensing and support requirements before migration.
			Key takeaway: For a legacy Windows application requiring OS-level control, Amazon EC2 running Windows Server is usually the most suitable choice.

<!-- Original question number: 21 -->
		21. Your application experiences sudden spikes in traffic. How can you ensure that it scales automatically to handle increased load?
		    Amazon EC2 Auto Scaling automatically increases or decreases the number of EC2 instances based on application demand, helping maintain performance, availability, and cost efficiency during traffic spikes.
			How it works
			- Auto Scaling Group (ASG): Manages a group of EC2 instances.
			- Minimum capacity: Defines the minimum number of instances to maintain.
			- Desired capacity: Defines the target number of instances.
			- Maximum capacity: Defines the maximum number of instances allowed.
			- Scaling policies: Automatically add or remove instances based on metrics such as CPU utilization or request count.
			- Application Load Balancer (ALB): Distributes incoming traffic across healthy instances.
		    Real-time scenario
			  Suppose I host a web application on EC2 with the following configuration:
				Setting	            Value
				Minimum capacity	2 instances
				Desired capacity	2 instances
				Maximum capacity	10 instances
				Scale-out threshold	Average CPU above 70%
				Scale-in threshold	Average CPU below 30%
				1. Normal traffic is handled by two EC2 instances.
				2. During a traffic spike, average CPU utilization exceeds 70%.
				3. EC2 Auto Scaling launches additional instances, subject to the scaling policy and capacity limits.
				4. The ALB distributes incoming requests across healthy instances.
				5. When traffic decreases, Auto Scaling terminates unnecessary instances while respecting the minimum capacity.
				Important interview points
			- EC2 Auto Scaling: Automatically adjusts instance count.
			- ALB: Distributes incoming application traffic.
			- CloudWatch: Monitors metrics and triggers alarms when configured.
			- Launch template: Defines the AMI, instance type, security groups, and other launch settings.
			- Target tracking scaling: Maintains a target metric, such as average CPU utilization at 50%.
			One-line answer: I would configure an EC2 Auto Scaling Group with minimum, desired, and maximum capacity, use CloudWatch metrics with a scaling policy, and place an ALB in front of the instances to handle sudden traffic spikes reliably.

<!-- Original question number: 55 -->
		55. Your application experiences unpredictable traffic patterns. How can you automatically adjust your EC2 instance capacity to meet demand?
		    "To handle unpredictable application traffic, I would implement Amazon EC2 Auto Scaling.
			EC2 Auto Scaling automatically adjusts the number of running EC2 instances based on demand and predefined scaling policies.
			I would create an Auto Scaling Group (ASG) and configure minimum, desired, and maximum instance capacities.
			For example, I could configure a minimum of 2 instances, a desired capacity of 2, and a maximum of 10 instances.
			I would configure target tracking scaling to maintain an average CPU utilization of approximately 60%.
			When traffic increases, Auto Scaling launches additional EC2 instances. When demand decreases, it terminates unnecessary instances to optimize costs.
			Additionally, I would integrate an Application Load Balancer to distribute traffic across healthy instances and deploy instances across multiple Availability Zones for high availability."
