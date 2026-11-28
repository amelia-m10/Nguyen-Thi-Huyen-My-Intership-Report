---
title: "Week 7 Worklog"
date: 2026-11-01
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---
{{% notice warning %}} 
⚠️ **Note:** The following information is for reference purposes only. Please **do not copy verbatim** for your own report, including this warning.
{{% /notice %}}


### Week 7 Objectives:

* Set up the AWS foundation with the team: tables, queues, and buckets.
* Verify the ingest flow end to end.
* Build the first version of the detection workers.
* Learn from a community event on cloud architecture, serverless, and asynchronous systems with SQS.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Review the budget alert and the current Free Tier usage. <br> - Confirm the project Region: ap-southeast-1 (Singapore). <br> - Create the jobs and cache tables with provisioned capacity of 5 RCU and 5 WCU and TTL enabled.                                                                                       | 26/10/2026 | 26/10/2026      |<https://cloudjourney.awsfcaj.com/> |
| 3   | - Create the fast queue, the file queue, and the dead-letter queue with a redrive policy.<br> - Create the raw uploads bucket with CORS and a lifecycle rule, and the reports bucket. <br> - Test a presigned upload with curl.                                               | 27/10/2026 | 27/10/2026      | <https://cloudjourney.awsfcaj.com/>|
| 4   | - Review the ingest Lambda: hash the payload with SHA-256, look up the cache, create the job, and route it to the right queue. <br> - Test the POST /scan route with sample requests and verify that messages arrive in the queues. | 28/10/2026 | 28/10/2026      |<https://cloudjourney.awsfcaj.com/> |
| 5   | - Set up the local project for the detection engine with folders for common code, detectors, and tests. <br> - Write scan_local.py so detectors can run on a laptop without AWS. <br> - Write the first pipeline that reads SQS records and saves a result.                           | 29/10/2026 | 29/10/2026      | <https://cloudjourney.awsfcaj.com/>  |
| 6   | - Write the first version of the fast worker (URL keywords, risky TLDs, and HTTPS check) and the file worker. <br> - Deploy both as Lambda functions with an SQS trigger and batch size 1. <br> - Run a smoke test and fix the IAM errors found.                                                                                     | 30/10/2026 | 30/10/2026      | <https://cloudjourney.awsfcaj.com/> |
| 7  | - Attend the event “AWS Cloud Architecture, Software Factories, and Career Growth”. <br> - Follow the technical sessions: building software factories at scale, AWS Lambda Web Functions (multi-concurrency and Active CPU Billing), and asynchronous systems with Amazon SQS. <br> - Follow the career sessions: preparing for the cloud industry, a 3-month AWS internship journey, and how to start contributing to open source. <br> - Note the takeaways and relate them to the project: choosing between synchronous processing and queue-decoupled processing, and the SQS design of the detection workers.                                                                          | 31/10/2026 | 31/10/2026      |Event: AWS Cloud Architecture, Software Factories, and Career Growth|


### Week 7 Achievements:

* Create the tables, queues, and buckets for the project.
* Verify that ingest creates jobs and routes messages correctly.
* Run detectors locally without AWS.
* Deploy the first working version of both workers.
* Attend the event on cloud architecture, software factories, and career growth.
