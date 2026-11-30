---
title: "Workshop overview"
date: 2026-11-30T00:00:00+07:00
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### Introduction and scope

JD Match CV is a recruitment workflow for candidates and company-scoped HR. The workshop follows the real source and W62 record, including their limits. This is not an S3 VPC Endpoint lab. Local validation is reproducible without AWS; cloud creation/updates require separate approval and can incur charges.

![JD Match CV — deployed architecture](../../images/jd-match-cv/current-architecture-draft.svg)

*JD Match CV architecture deployed in Singapore (ap-southeast-1).*

### Version boundary

| Version | State |
|---|---|
| Basic 46b4cdc | Preserved baseline at backup/basic-before-intermediate. |
| main 2390f68 | Latest local handover, including profile/CV/theme changes. |
| W62 application 5f3bf15 | Cloud record dated 30/11/2026; excludes newer R54/R55 UI changes. |
| Target/future | Cloud document worker, new cursor/GSI, matching V2 and NLP are not completed. |

### End-to-end data flow

1. Guests browse public company/job projections without private rubric fields.
2. Candidates authenticate and submit a synthetic CV to a selected JD; the API checks input and authorization.
3. The cloud adapter stores private objects in S3 and metadata/snapshots in DynamoDB.
4. Selected application INSERT events reach the review Lambda through DynamoDB Streams. This worker reviews application PDFs; it is not the new general document ingestion worker.
5. Conditional state changes guard retries; text extraction failures need manual review. DOCX application review needs manual HR handling in the current cloud scope.
6. HR views authorized applications and advances statuses. Candidates see their own history and scoped communication.
7. CloudWatch logs/metrics and three alarms observe processing; failed stream processing can send metadata to SQS.

### Why these services

Lambda removes a continuously running application server; DynamoDB stores scoped business records and emits events; S3 separates private document bytes from metadata. IAM roles grant runtime resource access separately from web roles. CloudWatch/SQS aid diagnosis and recovery; SAM/CloudFormation makes changes reviewable. The USD 5 account budget only alerts. No CloudFront, API Gateway, VPC, or NAT Gateway is deployed.

- **Live Demo Website (AWS Production):** [JD Match CV — Lambda Function URL](https://rzknkxhn4fzh7jyinbmeckhtba0mwxmp.lambda-url.ap-southeast-1.on.aws/)

### AWS Well-Architected Framework Alignment

| Pillar | Applied Design in JD Match CV |
|---|---|
| **Operational Excellence** | Infrastructure managed as code via AWS SAM/CloudFormation (`infra/template.yaml`, `infra/artifacts.yaml`) with reviewable Change Sets; centralized observability across 2 CloudWatch Log Groups and 3 Alarms (`Errors`, `Backlog`, `DeadLetters`). |
| **Security** | Separate Least-Privilege IAM roles (`ApiExecutionRole`, `ReviewWorkerRole`) scoped to `cv/*` and `logos/*`; S3 Block Public Access, SSE-S3 (`AES256`), BucketOwnerEnforced, and TLS-only bucket policies; backend session & company-scope enforcement. |
| **Reliability** | Asynchronous PDF review via DynamoDB Streams with `MaximumRetryAttempts=3`, `ReportBatchItemFailures`, conditional compare-and-set (CAS) updates, and SQS Failure Queue (14-day retention) for exhausted retries. |
| **Performance Efficiency** | Same-origin Lambda Function URL (Node.js 22, 512 MB) serving pre-compressed Brotli/Gzip static assets and REST API without extra proxy hops; targeted DynamoDB queries via 2 GSIs (`scope`, `secondary`) instead of full table scans. |
| **Cost Optimization** | Pay-per-use Serverless architecture (Lambda + DynamoDB On-Demand) avoiding idle EC2/NAT Gateway/API Gateway costs; 7-day log retention, 30-day artifact lifecycle expiration, estimated MVP cost of **2.08 USD/month** with a 5 USD/month AWS Budget alert. |

### Measurable acceptance criteria

Guest private endpoints are denied; cross-company HR reads are denied; a CV remains associated with its chosen version and JD snapshot; statuses move forward only. Invalid files produce controlled errors/manual review. Local checks and cloud checks must retain separate evidence.

- [R55: lint, types, 77 tests, build](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/verification/2026-11-30-r55-check.txt)
- [W62: AWS rollout and limits](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/AWS_ROLLOUT_2026-11-30.md)
- [CI main](https://github.com/HauTrungThanh/JD-Match-Cv/actions/runs/46308106292)
- [Worklog evidence index](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/worklog/EVIDENCE_INDEX.md)
