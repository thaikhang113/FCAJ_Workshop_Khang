---
title: "Acceptance checks and cost estimates"
date: 2026-11-30T00:00:00+07:00
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### Accept your own deployment

| Check | Expected result |
| --- | --- |
| Local | **http://127.0.0.1:4175/** and the sample job listings open. |
| AWS | Both new stacks reach **CREATE_COMPLETE**; the application stack's **FunctionUrl** opens the homepage and seeded job listings. |
| Application | The candidate sees the submission; the recruiter opens it and sets **Đang xem xét** (Under review); the candidate sees the new status. |
| Worker | Confirm **completed** or record a **manual** result for the exact PDF submission. For a persistent **pending** result, see [5.4.8]({{< relref "5-Workshop/5.4-AWS/5.4.8-operations" >}}). |

Record the checked-out commit, region, stack names and the result of each step. The figures below are the team's cost examples. The workshop uses **EnableAsyncReview=true**, matching the estimate profile; your lab bill depends on actual usage and how long the lab remains running.

A clean copy of commit **0dd11ef** passed dependency installation, build, Lambda packaging and SAM validation. The local homepage returned HTTP 200 and included **Frontend Developer Intern — Mạch số Studio** in the job catalog. This confirms local behavior and packaging; it does not record a new AWS stack deployment.

### Reference estimates and historical measurements


### 5.5.1. Cost Estimation Overview

The **USD 2.08/month** figure is an optional async-review profile entered in **AWS Pricing Calculator on 30 November 2026**: **Asia Pacific (Singapore), ap-southeast-1**, **On-Demand**, **USD**, without subtracting Free Tier, credits or tax. It is separate from recorded AWS account costs and is not the new repository template's default.

| Scope | Components |
|---|---|
| Calculator async-review profile | Two Lambda functions; DynamoDB On-Demand with two GSIs and Streams; CV and artifact S3 buckets; SQS failure destination; logs and three alarms |
| New repository default | `EnableAsyncReview=false`: one API Lambda, DynamoDB On-Demand, CV bucket and seven-day logs; no review worker, SQS, or review alarms |
| Lab in section 5.4 | Enables asynchronous review at creation, using the same set of resources as the estimate |
| Future improvements | CloudFront, OCR/NLP, semantic matching and generalized document worker; excluded |

The template has no EC2, API Gateway, VPC, NAT Gateway, load balancer, separately allocated public IPv4 or Route 53. Matching uses keywords and rubrics, without AI/ML charges. [Project source and template](https://github.com/HauTrungThanh/Match-JD-CV/tree/0dd11ef787d884475cca59b8dee3d38e0ce78331) define the lab configuration. The past AWS measurements below are separate reference data.

### 5.5.2. Usage Assumptions

The figures below are Calculator inputs. The AWS check contained 16 requests; no load test covered 500 or 1,000 concurrent users.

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

### 5.5.3. Optional async-review profile by AWS service

This table keeps the USD 2.08/month estimate for the profile with the review worker enabled. The new repository template disables that feature by default; its default profile is estimated separately in section 5.5.4.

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

### 5.5.4. Total Estimated Cost and Billing Records

| Item | USD |
|---|---:|
| Upfront Cost | **0.00** |
| Estimated Monthly Cost | **2.08** |
| Estimated 12-Month Cost | **24.96** |

The annual scenario holds traffic and average storage constant, without projecting CV/user growth. Use the estimate-level annual total rather than summing service annual values rounded at another level: CloudWatch exports USD 9.23, whereas 0.77 × 12 is USD 9.24.

**Excluded:** tax, paid Support, third-party domain/email, shared resources, build/redeploy, backup/PITR, retries and usage above the assumptions. The three alarms have no AlarmActions, so SNS/email is not included. Actual cost changes with request volume, data size, Region, rates and account benefits.

#### Cost by traffic level: 1, 500, and 1,000 users

Each user sends **one read-only request per day** for 30 days. The 500- and 1,000-user scenarios assume each day's requests arrive together. The estimate uses Singapore On-Demand prices before tax, Free Tier, and credits.

| Component | Assumption |
|---|---|
| AWS Lambda | One x86_64 invocation at 512 MB, billed for 200 ms |
| Amazon DynamoDB | One strongly consistent read of a 1 KB item |
| Response and logs | 50 KB sent over the Internet; 5 KB of CloudWatch logs with seven-day retention |

**One read request: USD 0.00001151442.** Baseline storage costs **USD 0.3375/month** for 1 GB of DynamoDB storage and 2.1 GB of S3 Standard storage.

| Users per batch | Requests/month | Cost per batch (USD) | Monthly request cost (USD) | Monthly total (USD) |
|---:|---:|---:|---:|---:|
| 1 | 30 | 0.00001151442 | 0.0003454326 | **0.34** |
| 500 | 15,000 | 0.00575721 | 0.1727163 | **0.51** |
| 1,000 | 30,000 | 0.01151442 | 0.3454326 | **0.68** |

The monthly total adds 30 batches of requests to the storage baseline, rounded to the nearest cent. [Inputs and service-level calculations](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-12-01-concurrent-cost-estimates.json).

| Monthly component | 500 visitors | 1,000 visitors |
|---|---:|---:|
| 1 GB DynamoDB + 2.1 GB S3 | USD 0.3375 | USD 0.3375 |
| API Lambda | USD 0.0280 | USD 0.0560 |
| DynamoDB reads | USD 0.0021 | USD 0.0043 |
| Internet transfer | USD 0.0900 | USD 0.1800 |
| CloudWatch logs, including seven-day retention | USD 0.0526 | USD 0.1052 |
| **Estimated total** | **USD 0.51** | **USD 0.68** |

These workloads are separate from the USD 2.08/month async-review profile. They use different traffic and resources. The default scenario has no CV uploads, S3 requests, worker, SQS, or alarms. More API/assets requests or applications require new inputs.

The visitor count describes a burst of requests; it does not prove the website can handle that load. AWS has no 500/1,000-user load-test result here. Latency, Lambda concurrency limits, DynamoDB partitions, retries, and real request volume can change both user experience and cost.

#### Why these services

The new repository template uses Lambda Function URL and DynamoDB On-Demand: charges follow invocations, request units, and storage instead of reserving compute/read-write capacity for quiet periods. A Function URL adds no API Gateway line item. This suits an MVP with uncertain traffic, **but does not prove it is always cheaper than EC2 or provisioned capacity**. No comparison estimate exists, so this report claims no savings amount or percentage.

#### Recorded account-level cost

The Billing cost-summary screenshot captured on **1 December 2026** shows **USD 0.00** month-to-date and **USD 0.03** in the “last month's total cost” card. A live **Bills** check at **4:53 PM GMT+7** for November showed bill status **Pending** and estimated grand total **USD 0.00**; AWS stated that Free Plan credits cover costs. On that Bills page, a separate “Highest AWS Region spend” card showed **USD 0.03** for **US East (N. Virginia)**. These are different account-level views. The November bill is not final, and none of these figures isolates JD Match CV.

![Billing summary with sensitive account header cropped out: (1) current month, (2) last month's total](../../images/jd-match-cv/cost/billing-cost-summary-cropped-annotated-2026-12-01.png)

**Read the image:** (1) **Month-to-date cost: USD 0.00**; (2) the dashboard’s **last-month cost card: USD 0.03**. Hollow boxes mark both values. The live Bills page showed a pending November estimate of USD 0.00; do not treat the dashboard card as a finalized payable amount. Account name, account number, and sign-in identity are not included.

The saved Cost Explorer snapshot from **30 November 2026** queried 29 November to before 1 December UTC, filtered to **ap-southeast-1**. It contains 29 November usage (07:00 on 29 November–07:00 on 30 November in Vietnam) and `Estimated=true`; it is not a closed billing period. Both the Billing screenshot and Cost Explorer snapshot are account-level evidence, not a project-only cost allocation.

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

USD 0.00 is the Cost Explorer value displayed to two decimals; it is not a finalized invoice or pre-credit operating cost. AWS Bills showed the November statement as Pending, with USD 0.00 estimated grand total, and noted that Free Plan credits cover eligible costs. The stack has the `Project=JDMatchCv` tag, but its Project group remains unallocated in this Cost Explorer snapshot. The table describes account usage in Singapore without isolating project resources. DynamoDB table/GSI usage and individual S3 buckets are not separated. AWS may update these values.

The earlier data collection made **three Cost Explorer queries**. The API may charge USD 0.01 per requested page, or approximately **USD 0.03** for the three single-page responses. This expected query charge has not appeared in the snapshot.

#### Usage-based cost calculation

The deployment-check sample matches 16 requests to 16 Lambda REPORT entries. Its total billed duration is 1.245 seconds at 512 MB, or **0.6225 GB-s**. Using the Singapore x86_64 Lambda rates retained in the deployment record:

- Compute: 0.6225 × USD 0.0000166667 ≈ USD 0.000010375.
- Requests: 16 × USD 0.0000002 = USD 0.0000032.
- Lambda-only sample total: **approximately USD 0.000013575 before benefits**.

This calculation covers the sample, not an invoice line item. Do not add it again to the 242 Cost Explorer requests. It excludes DynamoDB/GSIs, S3, CloudWatch, SQS, data transfer and other traffic. This small sample is not used as a monthly duration average; the monthly scenario uses the separate assumptions in section 5.5.2.

#### Test results

| Item | Recorded date | Result |
|---|---|---|
| Local lint, TypeScript, tests and build | 1 December 2026 | Passed on `feat/auth-profile-docs` at `f606681`; 78 tests succeeded. GitHub CI was not run for this verification. |
| AWS deployment | 30 November 2026 | jd-match-cv-demo is UPDATE_COMPLETE; both Lambda package hashes match the release. |
| Public API and guest access checks | 30 November 2026 | 16/16 checks passed: website, assets, job list/detail, publication/deadline dates, public projection and private API protection. |
| Lambda deployment-check sample | 30 November 2026 | 16 REPORT entries; total billed duration 1,245 ms at 512 MB; highest Max Memory Used 133 MB. |

Website: [JD Match CV](https://rzknkxhn4fzh7jyinbmeckhtba0mwxmp.lambda-url.ap-southeast-1.on.aws/). These AWS checks used read requests only. Authenticated application and CV-worker flows were not tested end-to-end in this run. There are no cloud load-test results for 500 or 10,000 concurrent users. The latest local profile/theme UI is newer than the AWS release.

The historic results apply to revision **f606681**. See the [1 December 2026 verification record](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-12-01-local-check-record.txt) for commands and scope.

![Summary of lint, TypeScript, 78 passing tests, build, and limited source-pattern security check on feat/auth-profile-docs at f606681](../../images/jd-match-cv/workshop/5-4-2-a-local-checks-2026-12-01.svg)

![Summary of Lambda package contents and successful SAM template validation; package checks do not indicate deployment](../../images/jd-match-cv/workshop/5-4-2-b-package-sam-2026-12-01.svg)

### 5.5.5. AWS Pricing Calculator evidence

- [Public Share Link — JD Match CV, Singapore MVP](https://calculator.aws/#/estimate?id=29d1ac87c73803a97c602642ba601f9f97988ba8), reopened as a saved estimate dated 30 November 2026; Calculator states a one-year link lifetime.
- [CSV exported directly from AWS Pricing Calculator](../../images/jd-match-cv/cost/2026-11-30-calculator-export.csv), preserved as downloaded on 30 November 2026.
- [Original JSON downloaded through Calculator Export](../../images/jd-match-cv/cost/2026-11-30-calculator-export.json), preserved unchanged. The abbreviated export omits some inputs; use the input ledger as well.
- [Assumptions and input ledger](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/COST_ESTIMATION_2026-11-30.md).
- [500/1,000 concurrent-user estimates](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/COST_ESTIMATION_2026-12-01.md) and [calculation JSON](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-12-01-concurrent-cost-estimates.json).
- [Console menus and screenshot instructions, Vietnamese](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/AWS_DEPLOY_SCREENSHOT_GUIDE_VI.md).

**Image 5.5-A — Estimate summary in AWS Pricing Calculator, captured on 30 November 2026.**

![Estimate total: (1) USD 2.08/month, (2) USD 24.96/12 months](../../images/jd-match-cv/cost/calculator-summary-cropped-annotated-2026-11-30.png)

**Image 5.5-B — Monthly cost column for seven services in Singapore.**

![AWS Pricing Calculator: (3) monthly cost by service](../../images/jd-match-cv/cost/calculator-services-cropped-annotated-2026-11-30.png)

The CSV keeps Calculator's original precision, such as `0.42000000000000004` for DynamoDB; the report displays **USD 0.42** as shown in the UI. Full inputs and formulas are available in the estimate ledger and scenario JSON. The service image focuses on monthly totals; it does not replace evidence that the application is running. Run 2 in [5.4.7]({{< relref "5-Workshop/5.4-AWS/5.4.7-end-to-end" >}}) verifies the candidate status and in-app notification. HR CV download encountered an authentication error, so full E2E remains PARTIAL.

### 5.5.6. Technology choices and cost control

| Status | Measure | Limitation |
|---|---|---|
| Present in template/records | Lambda and DynamoDB On-Demand; no EC2/NAT in topology | Avoids reserving compute/capacity for quiet periods; storage and alarms may still cost money |
| Configured | Seven-day logs; 30-day artifacts, one-day multipart abort | Preserve evidence/rollback packages; CVs do not inherit this lifecycle |
| In recorded release | Image compression, Brotli, hashed-asset caching | No measured savings percentage for this scenario |
| Recorded | USD 5/month Budget, actual alerts at 80%/100% | Account-wide, not a hard cap |
| Proposed after measurement | Bounded cloud E2E, memory/architecture comparison, index/access/retention review | Compare correctness, billed duration and usage before claiming savings |

Turning off the local computer does not stop AWS resources. The 500/1,000-user estimate assumes one request per user per day; it is not measured savings or a load-capacity claim. No same-workload comparison with EC2 or provisioned capacity is available.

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
- [Singapore service rates in Match-JD-CV](https://github.com/HauTrungThanh/Match-JD-CV/blob/f606681038f11bb664a09c220502237c5a6f8c50/scripts/measurement/prices-snapshot.json)
- [Cost Explorer service and usage-type response](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-11-30-singapore-service-usage-daily.json)
- [Project tag allocation response](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-11-30-singapore-project-tag-cost.json)
- [AWS Cost Explorer data updates](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- [Cost Explorer GetCostAndUsage API](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html)
- [Local verification record for the `feat/auth-profile-docs` branch](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-12-01-local-check-record.txt)
- [Historical deployment and Lambda REPORT records](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/AWS_ROLLOUT_2026-11-30.md)
- [AWS Lambda pricing](https://aws.amazon.com/lambda/pricing/)
- [AWS Cost Explorer pricing](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/pricing/)
- [Viewing Lambda CloudWatch logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs-view.html)
