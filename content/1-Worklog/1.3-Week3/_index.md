---
title: "Week 3 Worklog"
date: 2026-10-05
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Understand fundamental cloud networking concepts and build a custom **Amazon Virtual Private Cloud (VPC)** in `ap-southeast-2`.
* Configure Public/Private Subnets, Internet Gateway, NAT Gateway, Route Tables, Security Groups, NACLs, and intra-Region **VPC Peering**.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Review networking basics (IP, CIDR, Subnets, Routing) <br> - Learn Amazon VPC components: <br>&emsp; + Public Subnets & Private Subnets <br>&emsp; + Internet Gateway & NAT Gateway <br>&emsp; + Route Tables | 05/10/2026 | 05/10/2026 | <https://000003.awsfcaj.com/> |
| 3 | - **Practice building a VPC (Part 1):** <br>&emsp; + Create a Custom VPC in `ap-southeast-2` <br>&emsp; + Divide Public Subnets and Private Subnets across 2 Availability Zones (`ap-southeast-2a`, `ap-southeast-2b`) | 06/10/2026 | 06/10/2026 | <https://000003.awsfcaj.com/> |
| 4 | - **Practice building a VPC (Part 2):** <br>&emsp; + Create and attach an Internet Gateway to the VPC <br>&emsp; + Create a NAT Gateway in the Public Subnet <br>&emsp; + Configure Route Tables for Public and Private Subnets | 07/10/2026 | 07/10/2026 | <https://000003.awsfcaj.com/> |
| 5 | - Learn VPC network security: Security Groups and Network ACLs <br> - **Practice:** Configure Inbound/Outbound Rules on Security Groups and test IP filtering with Network ACLs | 08/10/2026 | 08/10/2026 | <https://000003.awsfcaj.com/> |
| 6 | - Learn cross-VPC connectivity with VPC Peering <br> - **Practice:** <br>&emsp; + Set up VPC Peering between 2 VPCs within `ap-southeast-2` and update Route Tables <br>&emsp; + Immediately delete the NAT Gateway and release Elastic IPs after the lab to preserve credits | 09/10/2026 | 09/10/2026 | <https://000019.awsfcaj.com/> |

### Week 3 Achievements:

* Understood **Amazon VPC** architecture and CIDR block allocation across Availability Zones in `ap-southeast-2` (`ap-southeast-2a`, `ap-southeast-2b`).
* Deployed a complete custom VPC including:
  * **Public Subnet**: Routed to the Internet Gateway for Web Servers / Load Balancers.
  * **Private Subnet**: Outbound-only Internet access via NAT Gateway to keep backend servers isolated.
* Distinguished and configured the two network firewall layers (**Security Groups** and **Network ACLs**).
* Connected two VPCs within `ap-southeast-2` via **VPC Peering** (matching the single-Region rule of the Free Plan) and deleted the NAT Gateway and Elastic IPs right after the lab to save credits.
