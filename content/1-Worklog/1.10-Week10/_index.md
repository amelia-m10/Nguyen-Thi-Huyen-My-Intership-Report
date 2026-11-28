---
title: "Week 10 Worklog"
date: 2026-11-22
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---
{{% notice warning %}} 
⚠️ **Note:** The following information is for reference purposes only. Please **do not copy verbatim** for your own report, including this warning.
{{% /notice %}}


### Week 10 Objectives:

* Add external reputation sources and a confidence level.
* Harden the workers against SSRF and protect the API keys.
* Test the whole system end to end with the frontend.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Integrate VirusTotal, Google Safe Browsing, URLhaus, and MalwareBazaar for links and file hashes. <br> - Handle the free quotas (VirusTotal allows 4 requests per minute and 500 per day) with backup keys and a low reserved concurrency. <br> - Register for the abuse.ch Auth-Key, which is now required.                                                                                                   | 16/11/2026 | 16/11/2026      |VirusTotal Docs; abuse.ch Docs |
| 3   | - Add a confidence level (HIGH, MEDIUM, or LOW) based on how many reputation sources answered, and never treat “unknown” as “safe”.<br> - Do not cache LOW confidence results. <br> - Add score ceilings for severe signals: a malware match sets the score to 0, and Safe Browsing or URLhaus matches cap it at 20.                                              | 17/11/2026 | 17/11/2026      | <https://hcm-rules.awsfcaj.com/> |
| 4   | -Protect the URL fetcher against SSRF: block private IP addresses, allow only ports 80, 443, 8080, and 8443, and limit redirect hops. <br> - Connect to the validated IP address to prevent DNS rebinding. <br> - Move the API keys from environment variables to SSM Parameter Store SecureString, with the environment variable taking priority. | 18/11/2026 | 18/11/2026      |OWASP SSRF Prevention Cheat Sheet|
| 5   | - Integrate with the team’s frontend: polling GET /scan/{job_id} every 2 seconds and uploading files through presigned URLs.<br> - Run end-to-end tests with phishing links, emails, and files and check the scores and reasons. <br> - Capture screenshots and a demo video, masking account IDs and URLs.                        | 19/11/2026 | 19/11/2026      | <https://cloudjourney.awsfcaj.com/> |
| 6   | - Review the CloudWatch logs and metrics of both workers and set the log retention to 7 days. <br> - Review the IAM permissions: SQS, DynamoDB, S3, and SSM access limited to the needed resources. <br> - Write down the known limitations of the engine.                                                                                | 20/11/2026 | 20/11/2026      | <https://cloudjourney.awsfcaj.com/> |


### Week 10 Achievements:

* Combine local analysis with four external reputation sources.
* Report a confidence level so that a missing answer never looks like a safe result.
* Protect the scanner against SSRF and keep API keys out of the code and environment.
* Complete the end-to-end test with the frontend and record a demo.
* Review logging and least-privilege permissions.
