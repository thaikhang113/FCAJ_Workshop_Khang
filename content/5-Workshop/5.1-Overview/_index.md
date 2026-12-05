---
title: "Workshop overview"
date: 2026-11-30T00:00:00+07:00
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

Run the same source in two environments:

| Environment | Website | Data |
| --- | --- | --- |
| Local | Node.js serves frontend and API | SQLite and local files |
| AWS | Lambda serves frontend and API through a Function URL | DynamoDB and private S3 |

The **jd-match-cv-artifacts** stack creates the deployment bucket. The **jd-match-cv-demo** stack creates the website, data stores and **DynamoDB Streams → review Lambda** flow, with SQS for failed records. Each environment has its own sample data.

**You're done when:** the local site shows sample jobs; your two AWS stacks reach **CREATE_COMPLETE**; the URL in **Outputs** opens the site; a candidate submits a PDF and sees the status after a recruiter updates it.

- **Live Demo Website (AWS):** [JD Match CV — Lambda Function URL](https://rzknkxhn4fzh7jyinbmeckhtba0mwxmp.lambda-url.ap-southeast-1.on.aws/)
- **Source Repository:** [Match-JD-CV on GitHub](https://github.com/HauTrungThanh/Match-JD-CV)

![JD Match CV — deployed architecture](../../images/jd-match-cv/current-architecture-draft.svg)

### AWS Well-Architected Framework Alignment

| Pillar | Applied Design in JD Match CV |
|---|---|
| **Operational Excellence** | Infrastructure managed as code via AWS SAM/CloudFormation (`infra/template.yaml`, `infra/artifacts.yaml`) with reviewable Change Sets; centralized observability across 2 CloudWatch Log Groups and 3 Alarms (`Errors`, `Backlog`, `DeadLetters`). |
| **Security** | Separate Least-Privilege IAM roles (`ApiExecutionRole`, `ReviewWorkerRole`) scoped to `cv/*` and `logos/*`; S3 Block Public Access, SSE-S3 (`AES256`), BucketOwnerEnforced, and TLS-only bucket policies; backend session and company-scope enforcement. |
| **Reliability** | Asynchronous PDF review via DynamoDB Streams with `MaximumRetryAttempts=3`, `ReportBatchItemFailures`, conditional compare-and-set (CAS) updates, and SQS Failure Queue (14-day retention) for exhausted retries. |
| **Performance Efficiency** | Same-origin Lambda Function URL (Node.js 22, 512 MB) serving pre-compressed Brotli/Gzip static assets and REST API without extra proxy hops; targeted DynamoDB queries via 2 GSIs (`scope`, `secondary`) instead of full table scans. |
| **Cost Optimization** | Pay-per-use Serverless architecture (Lambda + DynamoDB On-Demand) avoiding idle EC2/NAT Gateway/API Gateway costs; 7-day log retention, 30-day artifact lifecycle expiration, estimated MVP cost of **2.08 USD/month** with a 5 USD/month AWS Budget alert. |

Start at [5.2 — Prerequisites]({{< relref "5-Workshop/5.2-Prerequisites" >}}).
