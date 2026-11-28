---
title: "Week 4 Worklog"
date: 2026-10-11
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---
{{% notice warning %}} 
⚠️ **Note:** The following information is for reference purposes only. Please **do not copy verbatim** for your own report, including this warning.
{{% /notice %}}


### Week 4 Objectives:

* Understand Lambda configuration in depth.
* Learn Amazon SQS: visibility timeout, long polling, and dead-letter queues.
* Learn S3 presigned URLs and lifecycle rules, and DynamoDB TTL.
* Build a small asynchronous pipeline from end to end.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Study the Lambda handler, environment variables, memory, timeout, concurrency, and cold starts. <br> - Compare synchronous and asynchronous invocation, and learn how an SQS event source mapping uses batch size. <br> - Tune the memory and timeout of a test function and compare the Duration metric.                                                                                              | 05/10/2026 | 05/10/2026      |<https://cloudjourney.awsfcaj.com/> |
| 3   | - Learn SQS standard queues, visibility timeout, long polling, and message retention.<br> - Create a queue with a dead-letter queue and a maxReceiveCount redrive policy. <br> - Send and receive messages with boto3 and watch a failing message move to the dead-letter queue.                                                | 06/10/2026 | 06/10/2026      | <https://cloudjourney.awsfcaj.com/> |
| 4   | - Learn how a presigned PUT URL lets a browser upload straight to a private bucket, and how its expiry works. <br> - Upload a file to a private bucket through a presigned URL with curl, and configure CORS for browser uploads. <br> - Add a lifecycle rule that deletes old objects automatically.| 07/10/2026 | 07/10/2026      | <https://cloudjourney.awsfcaj.com/> |
| 5   | - Learn DynamoDB TTL, update expressions, and why boto3 needs Decimal instead of float. <br> - Create a jobs table with a TTL attribute and update an item’s status with UpdateItem.  <br> - Create a CloudWatch alarm on the number of visible messages in the dead-letter queue.             | 08/10/2026 | 08/10/2026      | <https://cloudjourney.awsfcaj.com/> |
| 6   |- Build a mini lab: HTTP API → Lambda (enqueue) → SQS → Lambda (worker) → DynamoDB. <br> - Test it with curl, read the logs, and fix the permission errors found along the way. <br> -Clean up the resources.                                                                                      | 09/10/2026 | 09/10/2026      | <https://cloudjourney.awsfcaj.com/> |


### Week 4 Achievements:

* Configure Lambda memory, timeout, and SQS batch size with a clear reason.
* Explain visibility timeout and use a dead-letter queue to isolate failing messages.
* Upload files directly to S3 with presigned URLs and expire old files with lifecycle rules.
* Use DynamoDB TTL and handle the float-to-Decimal rule.
* Complete an asynchronous API → queue → worker → database lab.
