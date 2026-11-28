---
title: "Week 9 Worklog"
date: 2026-11-15
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---
{{% notice warning %}} 
⚠️ **Note:** The following information is for reference purposes only. Please **do not copy verbatim** for your own report, including this warning.
{{% /notice %}}


### Week 9 Objectives:

* Build the Scoring Engine and refactor the workers into shared modules.
* Make the pipeline reliable and tune the Lambda and SQS settings.
* Cover the engine with unit tests.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Build the Scoring Engine with a RULES table that maps each signal code to its penalty, reason, and score ceiling. <br> - Count each signal only once and add a maximum penalty for each signal group to avoid over-penalizing.                                                                                             | 09/11/2026 | 09/11/2026      |<https://hcm-rules.awsfcaj.com/> |
| 3   | - Refactor the first version into shared modules so both workers reuse the same code. <br> - Return the reasons in Vietnamese together with a list of signals showing why the score is low. <br> - Write a build script that packages one deployment zip for both workers.                                             | 10/11/2026 | 10/11/2026      | <https://cloudjourney.awsfcaj.com/> |
| 4   | - Implement the failure policy: SCAN ERROR for analysis errors and retries with a dead-letter queue for storage errors. <br> - Make processing idempotent and read the remaining Lambda time to keep a safety margin for saving results. <br> - Test the dead-letter queue with a poison message. | 11/11/2026 | 11/11/2026      | <https://cloudjourney.awsfcaj.com/> |
| 5   | - Convert float values to Decimal before writing to DynamoDB. <br> - Tune the settings: timeout 45 seconds and 512 MB for the fast worker, 90 seconds and 1024 MB for the file worker. <br> - Raise the SQS visibility timeout to at least six times the Lambda timeout after seeing duplicate processing.                           | 12/11/2026 | 12/11/2026      | <https://cloudjourney.awsfcaj.com/> |
| 6   | - Write unit tests for the scoring, link, email, file, and pipeline code that need no network or AWS. <br> - Run the test suite and fix the bugs it finds.                                                                                    | 13/11/2026 | 13/11/2026      | Python unittest Docs |


### Week 9 Achievements:

* Build an explainable Scoring Engine with penalties, group limits, and ceilings.
* Share one codebase between the two workers and package it in one zip.
* Make the pipeline idempotent with a clear failure policy.
* Tune Lambda and SQS settings based on observed behavior.
*	Reach 113 unit tests that run in about one second.
