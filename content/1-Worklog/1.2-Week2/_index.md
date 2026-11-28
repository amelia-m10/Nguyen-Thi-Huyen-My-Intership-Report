---
title: "Week 2 Worklog"
date: 2026-09-27
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---
{{% notice warning %}} 
⚠️ **Note:** The following information is for reference purposes only. Please **do not copy verbatim** for your own report, including this warning.
{{% /notice %}}


### Week 2 Objectives:

* Apply the principle of least privilege with IAM users, groups, roles, and policies.
* Learn Amazon S3 and practice storing and publishing static content safely.
* Learn the basics of Amazon EC2 and launch a server within the Free Tier.
* Build the habit of cleaning up resources after every lab.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Study IAM identities and the structure of a JSON policy: Effect, Action, Resource, and Condition. <br> - Learn how policy evaluation works: an explicit deny always wins over an allow. <br> - Review the IAM security best practices.                                                                                              | 21/09/2026 | 21/09/2026 |<https://cloudjourney.awsfcaj.com/> |
| 3   | - Create the group dev-readonly and attach an AWS managed policy. <br> - Write a custom policy that allows access to one S3 prefix only and test it with the IAM Policy Simulator. <br> - Assume an IAM role from the CLI with STS and inspect the temporary credentials.| 22/09/2026 | 22/09/2026| <https://cloudjourney.awsfcaj.com/>|
| 4   | - Learn S3 buckets, objects, storage classes, versioning, and Block Public Access. <br> - Create a bucket, upload files from the console and with aws s3 sync, and enable versioning. <br> - Publish a small static page and review the bucket policy it needs. <br> - Generate a presigned URL for a private object and check that it stops working after it expires.    | 23/09/2026 | 23/09/2026      | <https://cloudjourney.awsfcaj.com/> |
| 5   | - Learn EC2 instance types, AMIs, key pairs, security groups, and EBS volumes. <br> - Launch a Free Tier eligible instance, install a web server with a user data script, and open only the required port. <br> - Connect over SSH, check the page in a browser, and terminate the instance.                          | 24/09/2026 | 24/09/2026      |  <https://cloudjourney.awsfcaj.com/>  |
| 6   | - Review the week’s labs and write short notes on each service. <br> - Check Free Tier usage and the budget alert. <br> - Delete every lab resource created this week: bucket, instance, volumes, and test IAM entities.                                                                           | 25/09/2026 | 25/09/2026      | <https://cloudjourney.awsfcaj.com/> |


### Week 2 Achievements:

*	Write a least-privilege custom policy and test it with the Policy Simulator.
*	Use STS to assume a role and work with temporary credentials.
* Create a versioned S3 bucket and publish a static page.
* Launch, access, and terminate an EC2 instance within the Free Tier.
* Clean up all lab resources and confirm the usage in Billing.
* Share a private S3 object safely with a presigned URL.
