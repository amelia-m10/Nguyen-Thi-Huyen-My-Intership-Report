---
title: "Week 6 Worklog"
date: 2026-10-25
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---
{{% notice warning %}} 
⚠️ **Note:** The following information is for reference purposes only. Please **do not copy verbatim** for your own report, including this warning.
{{% /notice %}}


### Week 6 Objectives:

* Design the data model and the API contract.
* Design the Scoring Engine and the detector modules.
* Design the error handling and the IAM permissions.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Design the table PhishingScanJobs: job_id, status, type, result, and an expires_at TTL of 7 days. <br> - Design the table PhishingScanCache: a SHA-256 target hash as the key and a 24-hour TTL. <br> - Define the job states: PENDING, PROCESSING, and COMPLETED.                                                                                                   | 19/10/2026 | 19/10/2026      |<https://cloudjourney.awsfcaj.com/> |
| 3   | - Design the API: POST /scan for link, email, and file, and GET /scan/{job_id} for the status and result. <br> - Design the file flow: the client receives a presigned PUT URL and uploads straight to S3. <br> - Define the result format: trust_score, risk_level, reasons, and details.                                               | 20/10/2026 | 20/10/2026      | <https://cloudjourney.awsfcaj.com/>  |
| 4   | - Design the Scoring Engine: start at 100 and subtract points for each signal. <br> - Define the risk levels: 80 or more is SAFE, 50 to 79 is SUSPICIOUS, and below 50 is DANGEROUS. <br> - Require every score to come with human-readable reasons. | 21/10/2026 | 21/10/2026      |<https://hcm-rules.awsfcaj.com/>  |
| 5   | - Design the detector modules for link, email, and file, and list the signals each one reports. <br> - Decide that detectors only report findings and the engine alone decides the points, so tuning happens in one place.                          | 22/10/2026 | 22/10/2026      | <https://hcm-rules.awsfcaj.com/> |
| 6   | - Design the failure policy: an analysis error becomes a SCAN ERROR result, while a storage error is retried by SQS and then goes to the dead-letter queue. <br> - Make message processing idempotent so a re-delivered message is skipped. <br> - Plan a least-privilege IAM role for each Lambda function.                                                                                   | 23/10/2026 | 23/10/2026      |<https://cloudjourney.awsfcaj.com/>  |


### Week 6 Achievements:

* Design the jobs and cache tables with TTL and the job state flow.
* Define the API contract, including the presigned upload flow.
* Design an explainable scoring model with clear risk levels.
* Separate detection from scoring in the design.
* Define the failure handling and IAM plan.
