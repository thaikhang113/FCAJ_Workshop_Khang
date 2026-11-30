---
title: "Week 6 Worklog"
date: 2026-10-26
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Master object storage and static website hosting on **Amazon S3**, together with S3 security and **VPC Endpoints**.
* Learn global content delivery with **Amazon CloudFront**.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Attend the **“Smart Plushies for Children”** event in collaboration with Operation Smile Vietnam at Room EC2, Level 36, Bitexco | 26/10/2026 | 26/10/2026 | |
| 3 | - **Onsite at AWS office (Bitexco Floor 26):** Study and practice Amazon S3 labs onsite <br> - Learn Amazon S3 basics (Buckets, Objects, Storage Classes, Versioning) <br> - **Practice:** <br>&emsp; + Create an S3 Bucket and enable Versioning <br>&emsp; + Upload source files and configure Static Website Hosting on S3 | 27/10/2026 | 27/10/2026 | <https://000057.awsfcaj.com/> |
| 4 | - Learn security best practices for Amazon S3 <br> - **Practice:** <br>&emsp; + Configure Block Public Access and Bucket Policies <br>&emsp; + Enable encryption and generate Pre-signed URLs for temporary file sharing | 28/10/2026 | 28/10/2026 | <https://000069.awsfcaj.com/> |
| 5 | - Learn about the Amazon CloudFront CDN <br> - **Practice:** Create a CloudFront Distribution connected to the S3 Bucket to speed up delivery and protect the origin bucket | 29/10/2026 | 29/10/2026 | <https://000094.awsfcaj.com/> |
| 6 | - Learn private S3 connectivity via VPC Endpoints <br> - **Practice:** Create a Gateway VPC Endpoint so EC2 in a Private Subnet accesses S3 without traversing the Internet, then empty and delete test S3 Buckets | 30/10/2026 | 30/10/2026 | <https://000111.awsfcaj.com/> |

### Week 6 Achievements:

* Attended the **“Smart Plushies for Children”** community event on 26/10/2026 with Operation Smile Vietnam, assembling and programming interactive sound-response sensor chips inside plushies for children's STEM learning.
* Understood object storage on **Amazon S3**, Storage Classes, and Object **Versioning**.
* Deployed a static website on **Amazon S3** delivered through **Amazon CloudFront** (blocking direct public S3 access and serving content exclusively via CloudFront).
* Practiced S3 security mechanisms (Bucket Policies, Block Public Access, encryption, Pre-signed URLs).
* Configured a **Gateway VPC Endpoint** allowing private EC2 instances to access S3 internally without NAT Gateway data charges.
