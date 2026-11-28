---
title: "Week 3 Worklog"
date: 2026-10-04
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---
{{% notice warning %}} 
⚠️ **Note:** The following information is for reference purposes only. Please **do not copy verbatim** for your own report, including this warning.
{{% /notice %}}


### Week 3 Objectives:

* Design a basic network with Amazon VPC.
* Compare relational and NoSQL databases and choose the right one for a use case.
* Run the first serverless code with AWS Lambda.
* Learn from the AWS events organized for the FCAJ community.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Learn the VPC building blocks: CIDR planning, subnets, route tables, Internet Gateway, and NAT Gateway. <br> - Compare security groups (stateful) with network ACLs (stateless). <br> - Draw a two-AZ design with public and private subnets. <br> - Learn that Lambda runs outside a VPC by default, and that a function inside a private subnet needs a NAT Gateway to reach the internet.                                                                                                     | 28/09/2026 | 28/09/2026      |<https://cloudjourney.awsfcaj.com/> |
| 3   |- Attend the AWS Cloud Day and AI Day Hanoi - Watch Party (08:00, 26th Floor, Bitexco Tower, Ho Chi Minh City). <br> - Follow the sessions about cloud and AI on AWS. <br> - Note the services and use cases that could fit the team project.                                               | 29/09/2026 | 29/09/2026      | Event: AWS Cloud Day and AI Day Hanoi - Watch Party |
| 4   | - Compare Amazon RDS with DynamoDB by access pattern, scaling, and cost model. <br> - Learn DynamoDB partition keys, sort keys, items, and capacity modes. <br> - Create a table and insert a few items in the console.  | 30/09/2026 | 30/09/2026      | <https://cloudjourney.awsfcaj.com/> |
| 5   | - Learn the serverless and event-driven model. <br> - Create a first Python Lambda function and run it with a test event. <br> - Read the logs in CloudWatch and review the execution role.                            | 01/10/2026 | 01/10/2026      | <https://cloudjourney.awsfcaj.com/> |
| 6   | - Build a small lab: a Lambda function that writes a test item to a DynamoDB table, with an execution role limited to that table. <br> - Test it with several test events and check the item and the logs.  <br> - Delete the lab resources and summarize the week’s notes.                                                                              | 02/10/2026 | 02/10/2026      | <https://cloudjourney.awsfcaj.com/> |


### Week 3 Achievements:

* Design a two-AZ VPC layout with subnets and routing.
* Explain the difference between security groups and network ACLs.
* Choose between RDS and DynamoDB based on access patterns.
* Create a DynamoDB table and a first Lambda function.
* Attend the AWS Cloud Day and AI Day Hanoi - Watch Party.
* Complete a Lambda-to-DynamoDB lab with a least-privilege execution role.
* Know when a Lambda function needs a VPC and what that costs in networking.

