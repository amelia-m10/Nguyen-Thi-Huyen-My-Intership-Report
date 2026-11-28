---
title: "Week 8 Worklog"
date: 2026-11-08
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---
{{% notice warning %}} 
⚠️ **Note:** The following information is for reference purposes only. Please **do not copy verbatim** for your own report, including this warning.
{{% /notice %}}


### Week 8 Objectives:

* Connect and get acquainted with members of First Cloud AI Journey.
* Understand basic AWS services, how to use the console & CLI.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Build the link detector: HTTPS, IP host, risky TLD, sensitive keywords, and the “@” trick in URLs. <br> - Add brand look-alike checks (for example paypa1), Punycode, and link shorteners.                                                                                                 | 02/11/2026 | 02/11/2026      | <https://cloudjourney.awsfcaj.com/>|
| 3   | - Add the domain age lookup through RDAP and the SSL certificate check. <br> - Follow the redirect chain with a hop limit and detect cross-domain redirects. <br> - Detect password forms on the landing page, including forms that post to another domain.                                              | 03/11/2026 | 03/11/2026      | ICANN RDAP |
| 4   |- Build the email detector: read SPF, DKIM, and DMARC results from the headers. <br> - Detect Reply-To, Return-Path, and display-name spoofing. <br> - Add rules for urgent, lure, and credential-request wording in English and Vietnamese, with accent-insensitive matching, and compare link text with the real address. | 04/11/2026 | 04/11/2026      | RFC 7489 (DMARC) |
| 5   | - Build the file detector: SHA-256 and MD5, magic bytes against the extension, double extensions, and the right-to-left override character. <br> - Add byte-pattern rules in the style of YARA, and Shannon entropy for executables and scripts. <br> - Inspect Office macros and remote templates, PDF active content, executables inside archives, and password forms in HTML.                         | 05/11/2026 | 05/11/2026      | <https://cloudjourney.awsfcaj.com/> |
| 6   | - Collect sample phishing links, emails, and files and run them through the workers. <br> - Record the false positives and false negatives and list the tuning tasks.                                                                                 | 06/11/2026 | 06/11/2026      | <https://hcm-rules.awsfcaj.com/> |


### Week 8 Achievements:

* Build working detectors for links, emails, and files.
* Support English and Vietnamese phishing wording, with and without accents.
*	Use RDAP, redirect analysis, and landing-page checks for links.
* Build a test sample set and a tuning list.
