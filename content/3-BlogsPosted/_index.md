---
title: "Blogs Posted"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This section lists the technical blog posts published by our team on the [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) community during our internship at **First Cloud AI Journey (FCAJ)**:

### [Blog 1 - Handling Flash Sales on AWS: Why Scaling AWS Lambda Can Crash Your Database, and How to Queue Requests with SQS FIFO + Step Functions](3.1-Blog1/)
*Author: Do Anh Kiet* — Breaks down three classic failure modes in naive serverless flash-sale architectures (**Connection Storm**, **Overselling**, and **partial transaction failures**), and walks through a resilient redesign using **API Gateway Direct Integration**, **Amazon SQS FIFO** with `MaximumConcurrency`, **Amazon DynamoDB Conditional Writes**, and **AWS Step Functions (Saga Pattern)**.

### [Blog 2 - How Much Autonomy Should Teams Have on AWS While Keeping Access Under Control?](3.2-Blog2/)
*Author: Hau Trung Thanh* — Explores enterprise AWS access governance based on **Centralized Governance, Decentralized Execution**: separating human identities (IAM Identity Center) from workload/AI Agent identities, combining **AWS Organizations (SCPs)**, **Permissions Boundaries**, **Policy Evaluation Logic**, and tightly scoped `iam:PassRole` controls.

### [Blog 3 - Amazon Bedrock AgentCore Harness for Enterprises: Empowering Each Department to Frame Its Own AI Agent](3.3-Blog3/)
*Author: Cao Thai Khang* — Examines how multi-department enterprises (Customer Support, Operations, HR) can run controlled self-service AI agents using **Amazon Bedrock AgentCore Harness**, decoupling team-managed **Skills** (S3/Git) from shared governance layers: **Firecracker microVM isolation**, **Outbound Execution Roles**, **Inbound Auth (SigV4 / OAuth JWT)**, **AgentCore Gateway**, and **CloudWatch Observability**.
