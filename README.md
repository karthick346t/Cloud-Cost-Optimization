**📌 Problem Statement**

In many AWS environments, EBS snapshots continue to exist even after their corresponding volumes or EC2 instances have been deleted. This leads to unnecessary and recurring storage charges.

This Lambda function resolves the issue by:

Scanning every snapshot in your account

Checking whether they are linked to active or stopped EC2 instances

Removing snapshots that are no longer needed

**🚀 Highlights**

Reviews all snapshots owned by your AWS account

Validates snapshots against EC2 volumes and instances

Deletes snapshots associated with:

Missing / deleted volumes

Volumes not attached to any instance

Supports scheduled execution using Amazon EventBridge

Built using Python + Boto3

🔧 **Process Flow**

Fetch all EBS snapshots

Retrieve EC2 instance and volume details

Validate whether each snapshot belongs to a valid, attached volume

Delete stale snapshots

Log all actions to CloudWatch Log
