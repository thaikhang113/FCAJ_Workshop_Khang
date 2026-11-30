---
title: "Week 5 Worklog"
date: 2026-10-19
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Set up a local development environment connected directly to ap-southeast-2 using **AWS Toolkit for VS Code**.
* Understand and configure load balancing with **Application Load Balancer (ALB)** and automatic scaling with **EC2 Auto Scaling** (using t3.micro).

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn about AWS Toolkit for VS Code <br> - **Practice:** Install VS Code, the AWS Toolkit extension, and connect to ap-southeast-2 | 19/10/2026 | 19/10/2026 | <https://000087.awsfcaj.com/> |
| 3 | - Study High Availability and Elastic Load Balancing (ALB, NLB) <br> - Learn about Target Groups and Health Checks | 20/10/2026 | 20/10/2026 | <https://000006.awsfcaj.com/> |
| 4 | - Study Amazon EC2 Auto Scaling: <br>&emsp; + Launch Templates (t3.micro) <br>&emsp; + Auto Scaling Groups (Min, Max, Desired Capacity) <br>&emsp; + Scaling Policies | 21/10/2026 | 21/10/2026 | <https://000006.awsfcaj.com/> |
| 5 | - **Onsite at AWS office (Bitexco Floor 26):** Practice the EC2 Auto Scaling lab in ap-southeast-2 onsite: <br>&emsp; + Create a Launch Template (t3.micro) with a pre-installed Web Server <br>&emsp; + Configure a Target Group and Application Load Balancer across 2 AZs (ap-southeast-2a, ap-southeast-2b) <br>&emsp; + Create an Auto Scaling Group attached to the ALB | 22/10/2026 | 22/10/2026 | <https://000006.awsfcaj.com/> <br> <https://000101.awsfcaj.com/> |
| 6 | - **Onsite at AWS office (Bitexco Floor 26):** Practice fault-tolerance testing onsite: <br>&emsp; + Stop 1 EC2 instance to verify automatic replacement by Auto Scaling <br>&emsp; + Delete the Auto Scaling Group, ALB, and Target Group after the lab to preserve credits | 23/10/2026 | 23/10/2026 | <https://000006.awsfcaj.com/> |
| 7 | - **Attend event:** First Cloud AI Journey Meetup (24/10/2026) at Bitexco Floor 26 (5 sessions on Voice AI, AWS RAM, AWS Pentest / Security Agent, Amazon Bedrock AgentCore, and Kiro Crew) | 24/10/2026 | 24/10/2026 | FCAJ Community Event |

### Week 5 Achievements:

* Installed and configured **AWS Toolkit for VS Code** to manage AWS resources in ap-southeast-2 directly from the local IDE.
* Deployed and integrated an **Application Load Balancer (ALB)** with an **EC2 Auto Scaling Group** using t3.micro instances:
  * Distributed web traffic evenly across EC2 instances in multiple Availability Zones in Sydney (ap-southeast-2a, ap-southeast-2b).
  * Verified **Health Checks** and automatic instance replacement when an instance fails.
* Cleaned up all Load Balancers and Auto Scaling Groups immediately after completing the lab.
* Attended the **First Cloud AI Journey Meetup (24/10/2026)**, gaining new insights into Voice AI audio processing, automated security testing, Amazon Bedrock, and applying AI Agents with Kiro Crew.
