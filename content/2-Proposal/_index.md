---
title: "Proposal"
date: 2026-11-30T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# JD Match CV — A serverless recruitment platform

### 1. Executive Summary

JD Match CV supports public job discovery, candidate CV/application management, and company-scoped recruitment. Its purpose is to keep JDs, document versions, statuses, and communication together for HR review. The running approach uses rubrics/keywords and text evidence requiring human confirmation. No deployed NLP model or unmeasured accuracy is claimed.

### 2. Problem Statement

CVs and JDs are often fragmented; changing criteria after receiving applications undermines consistency. Inappropriate document sharing exposes private information. Keyword scores cannot establish whether experience claims are truthful. This project addresses workflow, access control, and traceability; recruiters verify claims and make hiring decisions.

### 3. Solution Architecture

![JD Match CV — deployed architecture](../images/jd-match-cv/current-architecture-draft.svg)

*JD Match CV architecture deployed in Singapore (ap-southeast-1).*

| Component | Choice and rationale |
|---|---|
| AWS Lambda / Function URL | Same-origin API/web, usage-based execution and application authentication; AuthType NONE does not authorize every API request. |
| Amazon DynamoDB | Account/company/JD/application metadata, on-demand capacity, scope/secondary GSIs and Streams. |
| Amazon S3 | Private CVs/logos, Block Public Access and SSE-S3; a separate deployment artifact bucket. |
| AWS IAM | Separate API/worker execution roles scoped to required table/index/prefix operations. |
| Amazon CloudWatch | Seven-day logs, metrics and three alarms; alarms currently have no notification actions. |
| Amazon SQS | Failure metadata after stream mapping retries/event age; not the incoming CV queue. |
| AWS CloudFormation / AWS SAM | Reviewable infrastructure templates, artifacts, and change sets. |
| AWS Budgets | Account-wide USD 5 monthly alert, not an automatic spending cutoff. |

The browser calls the Function URL. The API checks sessions/company scope and writes S3 documents and DynamoDB metadata. Matching application INSERT events trigger the stream review worker, which reads PDFs and rubric snapshots and conditionally stores results. CloudWatch observes processing; SQS receives unhandled failure metadata. This deployed architecture has no API Gateway, CloudFront, VPC, or NAT Gateway.

### 4. Technical Implementation

React 19/TypeScript/Vite/CSS frontend; Node.js 22 ESM backend. Local storage is SQLite; the cloud adapter uses DynamoDB/S3. Local/cloud data are not automatically synchronized. ISO 8601 publication dates survive JD edits and display in Asia/Ho_Chi_Minh. CVs are versioned; applications retain JD/rubric snapshots.

**Current source:** project repository [Match-JD-CV](https://github.com/HauTrungThanh/Match-JD-CV), branch `main`, revision `d350ca3a4cb40bd83214fe92adc490ac27f6a663`. **AWS:** existing website stack `jd-match-cv-demo` was updated on 1 December 2026 through change set `match-jd-cv-main-d350ca3-20261201`. The change-set name and CloudFormation status do not independently verify the running package hash. **Verification:** E2E evidence dated 30 November predates this update; HR CV download had an authentication failure, so it does not establish that the updated revision passed E2E. Do not report unmeasured work as complete.

### 5. Timeline & Milestones

| Stage | Period | Content |
|---|---|---|
| Program orientation and AWS foundations | Weeks 1–2 | Planned: FCAJ Portal, AWS Console, IAM, S3, Lambda and DynamoDB. |
| Project scope and application development | Weeks 3–9 | Planned: business requirements, data design and JD Match CV development. |
| Testing and deployment | 30 Nov–1 Dec 2026 | Partial E2E evidence was recorded on 30 November; the existing stack was updated through a change set on 1 December. No post-update E2E evidence is available. |

### 6. Budget Estimation

#### MVP Cost Estimate via AWS Pricing Calculator (30/11/2026)

| AWS Service | Key Configuration | Estimated Monthly Cost (USD) |
|---|---|---:|
| AWS Lambda (API + Review Worker) | Node.js 22, 512 MB, x86_64 | 0.21 |
| Amazon DynamoDB | On-Demand, main table + 2 GSIs + Streams | 0.42 |
| Amazon S3 | Standard, 2 private buckets (CV/logo & artifacts) | 0.08 |
| Amazon CloudWatch | Standard Logs, Metrics & 3 Alarms | 0.77 |
| Amazon SQS | Stream mapping failure destination queue | 0.00 |
| Data Transfer | Singapore (`ap-southeast-1`) → Internet (5 GB) | 0.60 |
| **Total Estimate (On-Demand, before Free Tier)** | **Upfront: 0.00 USD · 12-Month: 24.96 USD** | **2.08** |

- Public share link: [AWS Pricing Calculator — JD Match CV (Singapore MVP)](https://calculator.aws/#/estimate?id=29d1ac87c73803a97c602642ba601f9f97988ba8) *(full planning assumptions and exported CSV/JSON files are detailed in Section 5.5)*.

#### AWS-Recorded Usage in Cost Explorer

AWS Cost Explorer was queried directly on **30 November 2026** for **29 November–1 December 2026 (exclusive), UTC**, filtered to **ap-southeast-1**. The response currently contains usage for **29 November 2026**, corresponding to 07:00 on 29 November–07:00 on 30 November in Vietnam. AWS marks these results **Estimated**; usage for 30 November has not appeared in this response.

| Service | AWS-recorded usage in Singapore | Unblended cost (USD) |
|---|---|---:|
| AWS Lambda | 242 requests; 17.023 GB-s | 0.00 |
| Amazon DynamoDB | 838 read request units; 719 write request units; 1 Streams request | 0.00 |
| Amazon S3 | 31 Tier 1 requests; 189 Tier 2 requests | 0.00 |
| Amazon SQS | 17 requests | 0.00 |
| Amazon CloudWatch | Recorded alarm usage and log ingestion | 0.00 |
| AWS CloudFormation | 42 resource operations | 0.00 |

USD 0.00 is the amount currently recorded by AWS, displayed to two decimal places. It is neither a finalized invoice nor the operating cost before benefits. The stack has Project=JDMatchCv, but Cost Explorer returns an unallocated Project group. This table therefore describes account usage in Singapore, without isolating project resources. DynamoDB table/GSI usage and individual S3 buckets are not separated. Values may change as AWS updates billing, applies benefits, or adjusts rounding.

Lambda charges depend on requests and execution time, DynamoDB uses on-demand capacity, and S3 depends on storage and requests. Logs are retained for seven days and artifacts for thirty days; the three alarms and retained data can incur charges while the site is idle. The USD 5 monthly budget is an alert, not a spending cutoff. Infrastructure changes and load tests require estimates for their own workloads.

- [Cost Explorer service and usage-type response](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-11-30-singapore-service-usage-daily.json)
- [Project tag allocation response](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-11-30-singapore-project-tag-cost.json)
- [AWS Cost Explorer data updates](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- [Cost Explorer GetCostAndUsage API](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html)

### 7. Risk Assessment

| Risk | Mitigation / current limit |
|---|---|
| False claims or context-poor keywords | Show evidence and manual review; HR verifies/interviews, no automatic hiring/rejection. |
| Cross-company access | Backend session/role/ownership and per-CV checks; not all branches accepted on cloud. |
| Rubric edits after receipt | Lock versions after first submission; snapshots and conditional transactions address races. |
| Duplicate events, worker failures, stream retention expiry | Idempotency/conditional updates, finite retries, alarms and failure destination; verify source records before replay. |
| Concurrency quota and lengthy parsing | Last observed account quota was 10; no load test; cloud document parsing remains synchronous in the API. |
| Request/image/storage costs | Alerts, asset optimization and bounded measurement; no automatic cost ceiling promised. |
| Data loss or incorrect rollback | No DB resets; separate data backups; code rollback does not restore data. W62 records PITR disabled. |

### 8. Expected Outcomes

A recruitment system with visitor/candidate/HR workflows, private CV storage, versioned criteria, and status history. The report records an AWS stack update; post-update E2E verification and the HR CV download flow still need evidence. Remaining outputs include demo/video, Calculator, a personally completed diagram, authentic daily records, and EN/VI documentation. No unmeasured savings, large-load performance, or model accuracy is promised.

### References

- [Match-JD-CV project repository at the reported revision](https://github.com/HauTrungThanh/Match-JD-CV/tree/d350ca3a4cb40bd83214fe92adc490ac27f6a663)
- [Application API and authorization](https://github.com/HauTrungThanh/Match-JD-CV/blob/d350ca3a4cb40bd83214fe92adc490ac27f6a663/backend/api.mjs)
- [PDF review worker](https://github.com/HauTrungThanh/Match-JD-CV/blob/d350ca3a4cb40bd83214fe92adc490ac27f6a663/backend/review-worker.mjs)
- [AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Lambda pricing](https://aws.amazon.com/lambda/pricing/)
- [DynamoDB pricing](https://aws.amazon.com/dynamodb/pricing/on-demand/)
- [S3 pricing](https://aws.amazon.com/s3/pricing/)
- [CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [FCAJ standards](https://hcm-rules.awsfcaj.com/project/standard)
