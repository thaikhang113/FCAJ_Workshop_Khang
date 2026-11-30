---
title: "Week 7 Worklog"
date: 2026-11-02
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Understand and practice relational databases with **Amazon RDS** (using **`db.t3.micro`** supported on the Free Plan) and NoSQL databases with **Amazon DynamoDB** in `ap-southeast-2`.
* Learn how to configure automated data backups with **AWS Backup**.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn about Amazon RDS relational databases: <br>&emsp; + DB Instances (`db.t3.micro`) & DB Engines (MySQL, PostgreSQL, Aurora) <br>&emsp; + Multi-AZ & Read Replicas | 02/11/2026 | 02/11/2026 | <https://000005.awsfcaj.com/> |
| 3 | - **Practice Amazon RDS in `ap-southeast-2`:** <br>&emsp; + Create a DB Subnet Group and launch RDS (`db.t3.micro`) in a Private Subnet <br>&emsp; + Configure Security Groups to allow only EC2 to connect to RDS (never opening `0.0.0.0/0`) | 03/11/2026 | 03/11/2026 | <https://000005.awsfcaj.com/> |
| 4 | - Learn about Amazon DynamoDB NoSQL databases (Always Free service): <br>&emsp; + Tables, Items, Attributes <br>&emsp; + Partition Keys & Sort Keys <br>&emsp; + On-Demand vs Provisioned Capacity (25 GB + 25 RCU/WCU free) | 04/11/2026 | 04/11/2026 | <https://000060.awsfcaj.com/> |
| 5 | - **Practice Amazon DynamoDB:** <br>&emsp; + Create a DynamoDB table in the Console in `ap-southeast-2` <br>&emsp; + Insert, update, delete, and query items (`Query`, `Scan`) via Console & AWS CLI | 05/11/2026 | 05/11/2026 | <https://000060.awsfcaj.com/> |
| 6 | - Learn centralized backup management with AWS Backup <br> - **Practice:** <br>&emsp; + Create a Backup Vault and scheduled Backup Plan <br>&emsp; + Delete the test RDS Instance after practice (unchecking *Create final snapshot* to avoid hidden storage costs) | 06/11/2026 | 06/11/2026 | <https://000013.awsfcaj.com/> |

### Week 7 Achievements:

* Distinguished use cases between relational databases (**Amazon RDS**) and non-relational databases (**Amazon DynamoDB**).
* Launched and connected from an application EC2 server to **Amazon RDS (`db.t3.micro`)** in a Private Subnet in `ap-southeast-2`; remembered to uncheck *Create final snapshot* when deleting lab databases to avoid draining storage credits.
* Designed **Amazon DynamoDB** tables (within the 25 GB Always Free allowance) with primary keys (Partition Key, Sort Key) and performed CRUD and query operations.
* Configured **AWS Backup** to schedule automated backups across storage and database services.
