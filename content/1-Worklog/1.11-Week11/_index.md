---
title: "Week 11 Worklog"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Finalize, verify end-to-end AWS deployment and cleanup for the team project **Match JD-CV**, and submit the internship report and Workshop before the deadline.
* Explore user authentication with **Amazon Cognito**, in-memory caching with **Amazon ElastiCache**, and highly available web application design.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Complete the Auth/Profile/Documents module import on branch feat/auth-profile-docs in the Match-JD-CV repository <br> - **Hands-on AWS E2E test (ap-southeast-2):** Deploy the disposable jd-match-cv-workshop lab stack via AWS CloudShell, verify the live Function URL, submit a synthetic PDF, confirm ReviewWorker scoring, and verify full cleanup <br> - Finalize the internship report, team Technical Summary, and submit the Workshop on FCAJ Portal | 30/11/2026 | 30/11/2026 | <https://hcm-rules.awsfcaj.com/instructions/workshop> |
| 3 | - Study user authentication with Amazon Cognito: <br>&emsp; + User Pools (sign-up, sign-in, user directory, JWT tokens) <br>&emsp; + Identity Pools (temporary credentials for AWS service access) <br> - Coordinate with the team to clean up README and documentation on the Match-JD-CV repository | 01/12/2026 | 01/12/2026 | <https://000081.awsfcaj.com/> |
| 4 | - Study in-memory caching with Amazon ElastiCache: <br>&emsp; + Compare Redis/Valkey and Memcached <br>&emsp; + Understand the Cache-Aside pattern to reduce database read load | 02/12/2026 | 02/12/2026 | <https://000061.awsfcaj.com/> |
| 5 | - Review and analyze the Highly Available Web Application lab: <br>&emsp; + Multi-AZ architecture combining Application Load Balancer, Auto Scaling Group, and resilient database tiers | 03/12/2026 | 03/12/2026 | <https://000101.awsfcaj.com/> |
| 6 | - Review core AWS concepts and integrate the team's latest illustrated Workshop guide and updated Proposal into the internship report | 04/12/2026 | 04/12/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 11 Achievements:

* Verified the complete deployment and cleanup lifecycle of the **JD Match CV** lab on AWS CloudShell in ap-southeast-2 (packaging, CloudFormation/SAM deployment, seeding 54 sample jobs, live Function URL checks, synthetic PDF upload, asynchronous ReviewWorker completion, and 100% resource cleanup).
* Submitted the personal internship report on **FCAJ Portal** and collaborated with the team to finalize the **FCAJ Submission** package.
* Understood how **Amazon Cognito** handles application user authentication and how **Amazon ElastiCache** reduces database read latency.
* Reinforced Multi-AZ high-availability web architecture principles and synced the team's newly illustrated Workshop walkthrough into the report website.
