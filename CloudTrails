	24. Your organization requires strict access controls and auditing for AWS resources. How can AWS CloudTrail help with this?
		    AWS CloudTrail is a monitoring and auditing service that records activity within your AWS account. It helps organizations track who performed an action, what action was performed, when it happened, and which resource was affected.
			Key benefits
				1. API activity tracking: Records AWS API calls made through the AWS Management Console, CLI, SDKs, and other supported interfaces.
				2. User accountability: Identifies the IAM user, role, or other identity associated with an API activity.
				3. Security auditing: Helps investigate unauthorized access, suspicious activity, and accidental resource changes.
				4. Compliance: Provides audit records to support internal security reviews and regulatory requirements.
				5. Centralized logging: Sends logs to Amazon S3 for long-term retention and can integrate with CloudWatch Logs for monitoring and alerting.
				6. Threat detection integration: CloudTrail events can be analyzed by services such as Amazon GuardDuty to identify potentially malicious activity.
			Real-time scenario
			Suppose an EC2 instance in production is unexpectedly terminated.
			As a Cloud Engineer, I would:
				1. Open CloudTrail Event history.
				2. Search for the TerminateInstances API event.
				3. Identify the IAM user or assumed role responsible for the action.
				4. Check the event timestamp, affected instance ID, source IP address when available, and request details.
				5. Investigate whether the termination was authorized and take corrective action if necessary.
			This helps establish what happened and supports incident investigation.
			        CloudTrail vs. CloudWatch
				Feature	 AWS CloudTrail	                       Amazon CloudWatch
				Primary   purpose	API activity auditing	    Metrics, logs, and operational monitoring
				Tracks	  Who did what and when	                Resource performance and application behavior
				Example	  Who deleted an S3 bucket?	            Why is EC2 CPU utilization high?
				Alerts	  Through integrations and event rules	Through metric and log alarms
			Important interview points
				- CloudTrail Event history: Provides recent management events, generally for the past 90 days per Region.
				- Trails: Deliver selected events to S3 and optionally CloudWatch Logs.
				- EventBridge: Can trigger automated responses to matching CloudTrail events.
				- Log file integrity validation: Helps detect whether delivered CloudTrail log files have been modified or deleted after delivery.
				- IAM: Controls who is authorized to perform AWS actions; CloudTrail records activity for auditing. CloudTrail does not itself prevent unauthorized actions.
			One-line interview answer: 
			       I would use AWS CloudTrail to record and audit AWS API activity, identify the identities behind resource changes, investigate security incidents, and support compliance requirements, with centralized log storage and alerts for sensitive operations.
