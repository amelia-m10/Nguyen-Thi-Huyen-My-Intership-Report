---
title: "Week 11 Worklog"
date: 2026-11-26
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---
{{% notice warning %}} 
⚠️ **Note:** The following information is for reference purposes only. Please **do not copy verbatim** for your own report, including this warning.
{{% /notice %}}


### Week 11 Objectives:

* Finalize the technical documentation, the Proposal, and the Workshop, including the cost estimate and the Well-Architected mapping.
* Study the next improvements for detection, security, and user management.
* Prepare the final demo, complete all internship deliverables, and clean up the resources.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Write the documentation for the detection workers and the Scoring Engine, including the rules table, the Lambda settings, and the environment variables. <br> -  Update the Proposal: the architecture diagram, the service table with reasons, and an expanded risk table. <br> - Document the known limitations: no ClamAV in the default Lambda runtime, simple YARA-style rules, rule-based text analysis, and partial RDAP coverage.                                                                                                   | 23/11/2026 | 23/11/2026      |<https://hcm-rules.awsfcaj.com/> |
| 3   | -Build the AWS Pricing Calculator estimate for ap-southeast-1 and check which free allowances are permanent and which last only 12 months. <br> - Update the Workshop: the Well-Architected mapping, the cost-optimization section, the estimate, and the monitoring evidence. <br> - Study the next improvements: Lambda container images to run ClamAV, yara-python to replace the simple byte-pattern rules, and Amazon Cognito for sign-in and a scan history page. <br> - Study API Gateway throttling, AWS WAF, and restricting CORS to the website origin, then write the future-work section of the Workshop.                                            | 24/11/2026 | 24/11/2026  | <https://cloudjourney.awsfcaj.com/> |
| 4   | - Rehearse the final demo end to end with a link, an email, and a file sample, and fix the small issues found. <br> - Record the final demo video. <br> - Prepare the presentation and the Q&A, especially the Scoring Engine, the failure handling, and the cost. | 25/11/2026 | 25/11/2026      | <https://hcm-rules.awsfcaj.com/> |
| 5   | - Complete the Self-Assessment. <br> - Check the internship checklist: attendance, event check-in photos, and the Worklog. <br> - Ask a mentor to review the Proposal and the Workshop and note the feedback.                           | 26/11/2026 | 26/11/2026      | <https://hcm-rules.awsfcaj.com/> |
| 6   | - Run the final check of all deliverables: Worklog (weeks 1-11), Proposal, Workshop, and Self-Assessment. <br> - After the final demo, clean up: API Gateway, Lambda functions and log groups, SQS queues, DynamoDB tables, S3 buckets, SSM parameters, and IAM roles, revoke the third-party API keys, and verify in Billing and Free Tier usage that no resources are still running.                                                                            | 27/11/2026 | 27/11/2026      | <https://hcm-rules.awsfcaj.com/> |


### Week 11 Achievements:

* Complete the engine documentation with rules, settings, and limitations.
* Complete the Proposal and Workshop with the architecture, rationale, risks, cost estimate, and future work.
* Understand which Free Tier allowances are permanent and which expire.
* Understand the next steps for stronger detection and security: ClamAV, real YARA, authentication, throttling, and stricter CORS.
* Complete the demo video, Self-Assessment, and final review, then clean up the resources.
