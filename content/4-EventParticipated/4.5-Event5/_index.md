---
title: "Event 5"
date: 2026-11-21
weight: 1
chapter: false
pre: " <b> 4.5. </b> "
---

# Summary Report: “AWS Student Community Day Vietnam 2026”

### Event Objectives

- Connect and network with the Cloud & AI student community across multiple universities in Ho Chi Minh City
- Meet and exchange study experiences with Leads of AWS Student Builder Groups from various universities
- Share practical knowledge on securing Amazon EC2 virtual servers on AWS

### Organizers & Speakers

- **Leads of AWS Student Builder Groups (SBG)** from universities in HCMC (HUFLIT, HCMUTE, PTIT, SGU, etc.)
- **AWS Study Group & First Cloud AI Journey (FCAJ) Community**

### Key Highlights

#### Security Best Practices for Amazon EC2

- **Security Group configuration rule**: Never leave `0.0.0.0/0` (allowing all IP addresses) open on management ports such as SSH (port 22) or RDP (port 3389)
- **Restricting access scope**: Open only required service ports and restrict access to specific IPs or internal Security Groups
- **Safe server access**: Combine Private Subnets, IAM Roles for EC2, and SSM Session Manager instead of exposing public management ports to the Internet

#### Student Community & University Leads Networking

- **Cross-university connection**: Networked directly with students and AWS club Leads from different universities
- **Sharing learning experiences**: Exchanged tips on studying AWS hands-on labs, building workshop projects, and participating in community activities

### Key Takeaways

#### EC2 Infrastructure Security

- **Avoid `0.0.0.0/0` on sensitive ports**: Always inspect Security Group Inbound Rules carefully to prevent exposing servers to the public Internet
- **Least Privilege for networking and IAM**: Grant only the minimum required network paths and permissions for applications to function

#### Community Networking

- **Meeting peers and university Leads**: Learned how student Leads from other universities organize study groups and cloud projects

### Applying to Work

- **Reviewing Security Groups in labs & Workshop**: Double-check that `0.0.0.0/0` is never left open on sensitive EC2 or RDS ports
- **Learning from the community**: Stay connected with peers and university Leads met at the event while building our final Workshop

### Event Experience

Attending **“AWS Student Community Day Vietnam 2026”** on 21/11/2026 at the 26th-floor Bitexco office was an enjoyable and welcoming weekend session:

#### Practical and memorable EC2 security lessons
- Learned practical ways to secure EC2 instances, especially remembering never to leave `0.0.0.0/0` open indiscriminately in Security Groups.

#### Networking with peers and university Leads
- The main highlight of the event was the open networking session, where I met many new friends and student Leads from different universities.

#### Lessons learned
- EC2 security starts with fundamental habits like strictly controlling allowed IP ranges (avoiding `0.0.0.0/0`) in Security Groups.
- Joining community days helps expand connections with fellow students passionate about Cloud.

#### Some event photos
![Check-in photo at AWS Student Community Day Vietnam 2026](/images/event5-checkin.jpg)

> Overall, the event not only reinforced essential EC2 security habits but also provided a great networking day to meet peers and student Leads from many universities.
