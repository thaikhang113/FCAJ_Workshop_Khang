---
title: "Week 8 Worklog"
date: 2026-11-09
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Learn system monitoring, log analysis, and alerting with **Amazon CloudWatch** and **VPC Flow Logs** in `ap-southeast-2`.
* Practice managing and accessing EC2 servers remotely and securely using **AWS Systems Manager (Session Manager)**.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn about Amazon CloudWatch monitoring (Always Free tier: 10 custom metrics & 1M API requests): <br>&emsp; + CloudWatch Metrics & Logs <br>&emsp; + CloudWatch Dashboards <br>&emsp; + CloudWatch Alarms | 09/11/2026 | 09/11/2026 | <https://000008.awsfcaj.com/> |
| 3 | - **Practice Amazon CloudWatch in `ap-southeast-2`:** <br>&emsp; + Create a CloudWatch Dashboard to track EC2 CPU and network metrics <br>&emsp; + Configure a CloudWatch Alarm with Amazon SNS to send email alerts when CPU exceeds a threshold | 10/11/2026 | 10/11/2026 | <https://000008.awsfcaj.com/> |
| 4 | - Learn about AWS Systems Manager (SSM) <br> - Understand how to connect to EC2 instances without opening SSH ports or running a Bastion Host | 11/11/2026 | 11/11/2026 | <https://000031.awsfcaj.com/> |
| 5 | - **Practice SSM Session Manager:** <br>&emsp; + Attach the `AmazonSSMManagedInstanceCore` IAM Role to EC2 `t3.micro` <br>&emsp; + Connect directly to the EC2 terminal in the browser via **Session Manager** | 12/11/2026 | 12/11/2026 | <https://000058.awsfcaj.com/> |
| 6 | - Learn network traffic monitoring with VPC Flow Logs <br> - **Practice:** Enable VPC Flow Logs publishing to CloudWatch Logs to inspect `ACCEPT` / `REJECT` packets, then disable and clean up lab resources | 13/11/2026 | 13/11/2026 | <https://000074.awsfcaj.com/> |

### Week 8 Achievements:

* Used **Amazon CloudWatch** (included in the Always Free tier on the Free Plan) to create monitoring Dashboards and configure automated email Alarms.
* Enabled and inspected **VPC Flow Logs** in CloudWatch Logs to verify network traffic and troubleshoot Security Group / NACL rules in `ap-southeast-2`.
* Understood **AWS Systems Manager** operations and connected directly to EC2 terminals in the browser using **SSM Session Manager** without opening port 22 or managing SSH keys.
