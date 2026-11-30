---
title: "Week 4 Worklog"
date: 2026-10-12
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Master launching, connecting to, and managing **Amazon Elastic Compute Cloud (EC2)** virtual servers (using **`t3.micro`** supported on the Free Plan in `ap-southeast-2`).
* Practice attaching **Amazon EBS** volumes, taking Snapshots, and granting permissions securely using **IAM Roles for EC2**.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn basic EC2 concepts in `ap-southeast-2`: <br>&emsp; + Free Tier eligible instance type (`t3.micro`) <br>&emsp; + Amazon Linux 2023 AMI & Key Pairs (`.pem`) <br>&emsp; + Elastic IPs <br> - SSH connection methods to EC2 | 12/10/2026 | 12/10/2026 | <https://000004.awsfcaj.com/> |
| 3 | - **Practice launching and connecting to EC2:** <br>&emsp; + Launch an EC2 instance (`t3.micro`) in a Public Subnet in `ap-southeast-2` and connect via SSH <br>&emsp; + Launch an EC2 instance in a Private Subnet and connect via a Bastion Host | 13/10/2026 | 13/10/2026 | <https://000004.awsfcaj.com/> |
| 4 | - Learn block storage with Amazon EBS <br> - **Practice:** <br>&emsp; + Create and attach an additional EBS Volume (`gp3`) to EC2 in the same Availability Zone (`ap-southeast-2a`) <br>&emsp; + Create an EBS Snapshot backup and restore a Volume | 14/10/2026 | 14/10/2026 | <https://000004.awsfcaj.com/> <br> <https://000088.awsfcaj.com/> |
| 5 | - Learn how to grant permissions to servers with IAM Roles for EC2 <br> - **Practice:** Create an IAM Role and attach it directly to an EC2 Instance to call AWS services without storing Access Keys | 15/10/2026 | 15/10/2026 | <https://000048.awsfcaj.com/> |
| 6 | - Learn EC2 User Data <br> - **Practice:** <br>&emsp; + Use User Data to automatically install a Web Server at launch on EC2 `t3.micro` <br>&emsp; + Terminate EC2 instances and delete unattached (`available`) EBS Volumes after the lab to preserve credits | 16/10/2026 | 16/10/2026 | <https://000004.awsfcaj.com/> |

### Week 4 Achievements:

* Mastered **Amazon EC2** configuration in `ap-southeast-2` (selecting **`t3.micro`** and `Amazon Linux 2023 AMI` supported on the Free Plan).
* Launched and connected via SSH to EC2 instances in both Public and Private Subnets.
* Managed **Amazon EBS** block storage:
  * Created and attached new EBS Volumes to EC2 instances in the same Availability Zone (`ap-southeast-2a`).
  * Created **EBS Snapshots** and made sure to delete unattached EBS Volumes after labs to avoid draining credits.
* Configured **IAM Roles for EC2**, following security best practices by avoiding hard-coded Access Keys on servers.
* Used **User Data** scripts to automatically install and start a Web Server when an EC2 instance boots.
