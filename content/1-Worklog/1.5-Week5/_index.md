---
title: "Week 5 Worklog"
date: 2026-10-18
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---
{{% notice warning %}} 
⚠️ **Note:** The following information is for reference purposes only. Please **do not copy verbatim** for your own report, including this warning.
{{% /notice %}}


### Week 5 Objectives:

* Choose the workshop project with the team and define its scope and roles.
* Research how phishing is detected and which services and data sources can help.
* Design the architecture and write the first draft of the Proposal.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Review the Workshop requirements and the evaluation criteria.<br> - Brainstorm project ideas with the team and score them on value, feasibility, Free Tier fit, and demo impact. <br> - Choose the topic: AWS Phishing Detection Engine, which scores links, emails, and attachments with a Trust Score from 0 to 100. <br> - Split the roles: infrastructure, frontend, and the detection workers with the Scoring Engine.                                                                                                   | 12/10/2026 | 12/10/2026      |<https://hcm-rules.awsfcaj.com/>|
| 3   | - Research phishing signals for links: IP hosts, risky TLDs, look-alike brand names, Punycode, and newly registered domains. <br> - Research email signals: SPF, DKIM, and DMARC results, Reply-To mismatch, and urgent or credential-request wording. <br> - Research file signals: double extensions, magic bytes, Office macros, PDF active content, and entropy.                                               | 13/10/2026 | 13/10/2026      |RFC 7208 (SPF), RFC 6376 (DKIM), RFC 7489 (DMARC)|
| 4   | - Review the free reputation sources: VirusTotal, Google Safe Browsing, URLhaus, and MalwareBazaar, with their quotas. <br> - Select the AWS services and write the reason for each: API Gateway HTTP API, Lambda, SQS, DynamoDB, S3, and CloudWatch. <br> - Draw the architecture diagram and number the data flow, with separate fast and file queues. | 14/10/2026 | 14/10/2026      | <https://cloudjourney.awsfcaj.com/> |
| 5   | - Draft the Proposal: Executive Summary, Problem Statement, and Solution Architecture.                           | 15/10/2026 | 15/10/2026      |<https://hcm-rules.awsfcaj.com/>|
| 6   | - Draft the Proposal: Technical Implementation, Timeline, Budget, Risks, and Expected Outcomes. <br> - Review the draft with the mentors and the team and list the feedback.                                                                                      | 16/10/2026 | 16/10/2026      | <https://hcm-rules.awsfcaj.com/> |


### Week 5 Achievements:

* Select and scope the project with clear roles for each team member.
* Understand the main phishing signals for links, emails, and files.
* Understand the free reputation sources and their limits.
* Complete the architecture diagram and the service rationale.
* Complete the first Proposal draft and collect feedback.

