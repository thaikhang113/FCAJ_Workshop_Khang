---
title: "Validation, monitoring and cost"
date: 2026-11-30T00:00:00+07:00
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### 5.5.1. Cost Estimation Overview

To budget for JD Match CV as a small MVP, I configured **AWS Pricing Calculator on 30 November 2026**: **Asia Pacific (Singapore), ap-southeast-1**, **On-Demand**, **USD**, without subtracting Free Tier or credits. This region matches `jd-match-cv-demo`. The planning estimate is separate from recorded AWS usage and costs.

| Scope | Components |
|---|---|
| Deployed and estimated | Two Lambda functions and Function URL; DynamoDB with two GSIs and Streams; CV/logo and artifact S3 buckets; SQS failure destination; CloudWatch logs and three alarms |
| Existing governance | SAM/CloudFormation, two separate IAM roles, account-wide USD 5 monthly Budget |
| Incomplete on AWS | Generalized document worker and newer index/pagination changes; no extra resources priced for these |
| Future improvements | CloudFront, OCR/NLP and semantic matching, excluded from this estimate |

The priced topology has no EC2, API Gateway, VPC, NAT Gateway, load balancer, separately allocated public IPv4 or Route 53. Matching uses keywords/rubrics, without AI/ML charges. [Source and infrastructure](https://github.com/HauTrungThanh/JD-Match-Cv/tree/2390f6897a3f830c53497370ea0a9df41a280e0e) provide the reference; W62 records AWS code `5f3bf15`, excluding some newer local UI changes.

### 5.5.2. Usage Assumptions

These are **Planning Assumptions**, not production measurements or load-test results.

| Parameter | Monthly assumption | Basis / limitation |
|---|---|---|
| Users / jobs | 500 active users; 54 vacancies | MVP/demo catalogue, not 500 concurrent users |
| CV uploads | 1,000 PDFs, approximately 2 MB each | Around two versions/user; library upload does not submit an application |
| PDF applications / worker | 900 applications; 1,000 total invocations | 100 invocations allowed for retries/duplicate triggers |
| Frontend + API Lambda | 100,000 requests; 200 ms average billed duration | Assets/API calls; duration not measured for this workload |
| Review Lambda | 2,000 ms average billed duration | Small-PDF assumption, not a two-second guarantee |
| Both Lambda functions | x86_64, 512 MB; 512 MB ephemeral storage; buffered | No Provisioned Concurrency or SnapStart |
| DynamoDB + two GSIs | Total 500,000 RRU; 100,000 WRU; 1 GB storage | Budgeted billable units include index/transaction effects, not API-call counts |
| S3 Standard | Average 2 GB CV/logo + 0.1 GB artifacts; 5,000 write/list; 10,000 read/other | Supporting activity within request budgets |
| CloudWatch | 0.5 GB ingest; 1 GB query scan; 10,000 GetMetricData metrics; 1,000 other API calls; 3 alarm metrics | Small monitoring allowance, no Lambda Insights/RUM |
| SQS Standard | 30 request units | 10 sends + 10 receives + 10 deletes; payload ≤64 KB; no empty polling |
| Internet outbound | 5 GB total from Function URL | Backend responses/images/CVs, without charging the same bytes again under S3 |

**DynamoDB normalization:** 1 KB items, one million eventual reads and 0.1 million standard writes in Calculator represent 500,000 RRU/100,000 WRU. This converts units; code still uses strongly consistent reads and transactions. The 1 GB storage includes GSIs and is not multiplied by three. DynamoDB Streams GetRecords for Lambda triggers is not charged under pricing, so no duplicate paid stream-read line is added.

**Retention:** AWS keeps logs for seven days; the CloudWatch Calculator form assumes one month after 15% compression, or 0.075 GB-month. This is a conservative archive allowance, not the deployed retention. S3 volume is a monthly average; no automatic CV deletion lifecycle exists. Continued accumulation requires a revised storage forecast.

### 5.5.3. AWS Service Cost Breakdown

| AWS Service | Configuration | Estimated Usage | Monthly Cost (USD) | Purpose |
|---|---|---|---:|---|
| Lambda API | 512 MB, x86_64 | 100,000 × 200 ms | 0.19 | Web/API |
| Lambda review | 512 MB, x86_64 | 1,000 × 2,000 ms | 0.02 | CV review |
| DynamoDB | Standard on-demand, table + 2 GSIs | 500,000 RRU; 100,000 WRU; 1 GB | 0.42 | Metadata/workflows |
| S3 | Standard, two private buckets | 2.1 GB; 5,000 write/list; 10,000 read/other | 0.08 | CVs/logos/artifacts |
| CloudWatch | Standard logs, APIs, queries, 3 alarm metrics | Assumptions above | 0.77 | Monitoring |
| SQS | Standard failure destination | 30 request units | 0.00 | Failure information |
| Data Transfer | Singapore → Internet | 5 GB before allowances | 0.60 | Function URL responses |
| **Total** | | | **2.08** | |

Rows match the [saved Calculator estimate](https://calculator.aws/#/estimate?id=29d1ac87c73803a97c602642ba601f9f97988ba8), priced **30 November 2026**. SAM/IAM have no separate charge for this use; CloudFormation managing AWS resources adds no fixed server charge. Function URL does not add API Gateway charges.

Lambda formula: requests × request rate + requests × billed seconds × memory GB × GB-second rate. API: `100000 × 0.0000002 + 100000 × 0.2 × 0.5 × 0.0000166667 ≈ 0.186667 USD`, displayed **0.19 USD**. Transfer: `5 × 0.12 = 0.60 USD`. SQS: `30 × 0.0000004 = 0.000012 USD`, rounded **0.00 USD**, not a free operating rate.

Calculator rounds at multiple levels, so unrounded formulas may differ slightly from displayed values. The AWS export remains unchanged. [Detailed inputs, formulas and limitations](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/COST_ESTIMATION_2026-11-30.md) record unit conversions and price checks.

### 5.5.4. Total Estimated Cost

| Item | USD |
|---|---:|
| Upfront Cost | **0.00** |
| Estimated Monthly Cost | **2.08** |
| Estimated 12-Month Cost | **24.96** |

The annual scenario holds traffic and average storage constant, without projecting CV/user growth. Use the estimate-level annual total rather than summing service annual values rounded at another level: CloudWatch exports USD 9.23, whereas 0.77 × 12 is USD 9.24.

**Excluded:** tax, paid Support, third-party domain/email, shared resources; build/redeploy/requests above assumptions; Cost Explorer APIs and optional S3 request metrics; backup/PITR, currently disabled; retries, init, scans or storage exceeding budgets. The three alarms have no AlarmActions, so SNS/email is not claimed deployed. Actual cost depends on usage, region, prices and account benefits. No new Billing query was run for this edit.

#### AWS-recorded cost

AWS Cost Explorer was queried directly on **30 November 2026** for **29 November–1 December 2026 (exclusive), UTC**, filtered to **ap-southeast-1**. The response currently contains usage for **29 November 2026**, corresponding to 07:00 on 29 November–07:00 on 30 November in Vietnam. AWS marks these results **Estimated**; usage for 30 November has not appeared in this response.

**Repeat the Console check:**

1. Open **Billing and Cost Management → Cost Explorer → Cost and usage**. Select the period; wait for data for the full period before treating it as complete.
2. Choose **Unblended costs**, a custom date range, and **Group by: Service**. Filter **Region: Asia Pacific (Singapore)** for `ap-southeast-1`, and record the displayed date/time basis.
3. Export the table if evidence is needed. Record retrieval time, dates actually returned, **Estimated/Final** state, currency and displayed precision. Never describe Estimated data as a finalized invoice.
4. Change **Group by** to **Charge type** to inspect Credits, Refunds and adjustments. Compare charges, credits/refunds and payable amount in Bills after the period closes; do not infer net payable from the service-level Unblended view.
5. The stack has `Project=JDMatchCv`, but Cost Explorer did not allocate the project group in this snapshot. Region-filtered totals are account-level, not proven application-only costs; do not attribute them to the app without a valid split.

The retained export does not include a Credits/Refunds breakdown or finalized Net payable. Those values are **not verified**; inspect **Bills → Charges by service / Payments** after AWS closes the billing period.

| Service | AWS-recorded usage in Singapore | Unblended cost (USD) |
|---|---|---:|
| AWS Lambda | 242 requests; 17.023 GB-s | 0.00 |
| Amazon DynamoDB | 838 read request units; 719 write request units; 1 Streams request | 0.00 |
| Amazon S3 | 31 Tier 1 requests; 189 Tier 2 requests | 0.00 |
| Amazon SQS | 17 requests | 0.00 |
| Amazon CloudWatch | Recorded alarm usage and log ingestion | 0.00 |
| AWS CloudFormation | 42 resource operations | 0.00 |

USD 0.00 is the amount currently recorded by AWS, displayed to two decimal places. It is neither a finalized invoice nor the operating cost before benefits. The stack has Project=JDMatchCv, but Cost Explorer returns an unallocated Project group. This table therefore describes account usage in Singapore, without isolating project resources. DynamoDB table/GSI usage and individual S3 buckets are not separated. Values may change as AWS updates billing, applies benefits, or adjusts rounding.

The earlier data collection made **three Cost Explorer queries**. The API may charge USD 0.01 per requested page, or approximately **USD 0.03** for the three single-page responses. This expected query charge has not appeared in the snapshot. This estimate update reuses that snapshot without making new Billing queries.

#### Usage-based cost calculation

The deployment-check sample matches 16 requests to 16 Lambda REPORT entries. Its total billed duration is 1.245 seconds at 512 MB, or **0.6225 GB-s**. Using the Singapore x86_64 Lambda rates retained in the deployment record:

- Compute: 0.6225 × USD 0.0000166667 ≈ USD 0.000010375.
- Requests: 16 × USD 0.0000002 = USD 0.0000032.
- Lambda-only sample total: **approximately USD 0.000013575 before benefits**.

This calculation covers the sample, not an invoice line item. Do not add it again to the 242 Cost Explorer requests. It excludes DynamoDB/GSIs, S3, CloudWatch, SQS, data transfer and other traffic. This small sample is not used as a monthly duration average; the monthly scenario uses the separate assumptions in section 5.5.2.

#### Test results

| Item | Results recorded on 30 November 2026 |
|---|---|
| Local lint, TypeScript, tests and build | Passed; 77 tests succeeded and GitHub CI passed. |
| AWS deployment | jd-match-cv-demo is UPDATE_COMPLETE; both Lambda package hashes match the release. |
| Public API and guest access checks | 16/16 checks passed: website, assets, job list/detail, publication/deadline dates, public projection and private API protection. |
| Lambda deployment-check sample | 16 REPORT entries; total billed duration 1,245 ms at 512 MB; highest Max Memory Used 133 MB. |

Website: [JD Match CV](https://rzknkxhn4fzh7jyinbmeckhtba0mwxmp.lambda-url.ap-southeast-1.on.aws/). These AWS checks used read requests only. Authenticated application and CV-worker flows were not tested end-to-end in this run. There are no cloud load-test results for 500 or 10,000 concurrent users. The latest local profile/theme UI is newer than the AWS release.

### 5.5.5. AWS Pricing Calculator Reference

- [Public Share Link — JD Match CV, Singapore MVP](https://calculator.aws/#/estimate?id=29d1ac87c73803a97c602642ba601f9f97988ba8), reopened as a saved estimate dated 30 November 2026; Calculator states a one-year link lifetime.
- [CSV exported directly from AWS Pricing Calculator](../../images/jd-match-cv/cost/2026-11-30-calculator-export.csv), preserved as downloaded on 30 November 2026.
- [Original JSON downloaded through Calculator Export](../../images/jd-match-cv/cost/2026-11-30-calculator-export.json), preserved unchanged. The abbreviated export omits some inputs; use the input ledger as well.
- [Assumptions and input ledger](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/COST_ESTIMATION_2026-11-30.md).
- [Console menus and screenshot instructions, Vietnamese](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/AWS_DEPLOY_SCREENSHOT_GUIDE_VI.md).

**Image 5.5-A — My Estimate, captured on 30 November 2026.**

![Calculator: JD Match CV, USD 2.08/month and USD 24.96/12 months](../../images/jd-match-cv/calculator-summary-2026-11-30.jpg)

![Seven estimated service rows in Singapore on AWS Pricing Calculator](../../images/jd-match-cv/calculator-services-2026-11-30.jpg)

The CSV retains the tool's exported precision, such as `0.42000000000000004` for DynamoDB; the table displays **USD 0.42** as in the UI. [DynamoDB calculations](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-11-30-calculator-ddb.txt) and [CloudWatch calculations](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-11-30-calculator-cloudwatch.txt) were saved from Calculator content for verification. Per-service input screenshots remain pending. Section 5.4 includes production/HR captures from 30 November; initial tool/package and pre-Execute evidence remain incomplete. Run 2 in 5.4.8 verifies updated status and in-app notification from the candidate account. HR CV download encountered an authentication error, so full E2E remains PARTIAL. Calculator evidence does not replace running-system evidence.

### 5.5.6. Cost Optimization Strategy

| Status | Measure | Limitation |
|---|---|---|
| Present in template/records | On-demand Lambda/DynamoDB; no persistent EC2/NAT | Storage/alarms can incur charges without visits |
| Configured | Seven-day logs; 30-day artifacts, one-day multipart abort | Preserve evidence/rollback packages; CVs do not inherit this lifecycle |
| In recorded release | Image compression, Brotli, hashed-asset caching | No measured savings percentage for this scenario |
| Recorded | USD 5/month Budget, actual alerts at 80%/100% | Account-wide, not a hard cap |
| Proposed after measurement | Bounded cloud E2E, memory/architecture comparison, index/access/retention review | Compare correctness, billed duration and usage before claiming savings |
| Production retirement after owner approval | Follow section 5.6: preserve and verify retained data, stop ingress, review DeletionPolicy, handle application/artifact stacks separately, inspect retained resources | The report documents the sequence only; production service and resources have not been stopped or deleted |

Turning off the local computer does not stop AWS resources. No measured savings, 500/10,000-user concurrency capacity or model accuracy is promised.

### References

- [FCAJ report requirements](https://hcm-rules.awsfcaj.com/project/content)
- [AWS Pricing Calculator documentation](https://docs.aws.amazon.com/pricing-calculator/)
- [Saving and sharing estimates](https://docs.aws.amazon.com/pricing-calculator/latest/userguide/save-share-estimate.html)
- [Export estimates](https://docs.aws.amazon.com/pricing-calculator/latest/userguide/export-estimate.html)
- [Lambda pricing](https://aws.amazon.com/lambda/pricing/)
- [DynamoDB on-demand pricing and Streams](https://aws.amazon.com/dynamodb/pricing/on-demand/)
- [S3 pricing](https://aws.amazon.com/s3/pricing/)
- [CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [SQS pricing](https://aws.amazon.com/sqs/pricing/)
- [Data Transfer pricing](https://aws.amazon.com/ec2/pricing/on-demand/#Data_Transfer)
- [CloudFormation pricing](https://aws.amazon.com/cloudformation/pricing/)
- [AWS Budgets pricing](https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/)
- [Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)
- [W60 service rates, SKUs and lookup dates](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/verification/2026-11-30-w60-prices.json)
- [W60 transfer rates](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/verification/2026-11-30-w60-transfer-prices.json)
- [Cost Explorer service and usage-type response](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-11-30-singapore-service-usage-daily.json)
- [Project tag allocation response](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-11-30-singapore-project-tag-cost.json)
- [AWS Cost Explorer data updates](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- [Cost Explorer GetCostAndUsage API](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html)
- [Local quality-check results](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/verification/2026-11-30-r55-check.txt)
- [Deployment record and Lambda REPORT data](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/AWS_ROLLOUT_2026-11-30.md)
- [AWS Lambda pricing](https://aws.amazon.com/lambda/pricing/)
- [AWS Cost Explorer pricing](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/pricing/)
- [Viewing Lambda CloudWatch logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs-view.html)
