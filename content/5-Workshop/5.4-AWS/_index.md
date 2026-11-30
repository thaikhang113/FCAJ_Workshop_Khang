---
title: "AWS deployment guide"
date: 2026-11-30T00:00:00+07:00
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

### Objective

Deploy JD Match CV from source to an HTTPS website on AWS, then trace public job browsing, candidate CV submission, and HR application review. Each child page provides actions, configuration, expected checks, and spaces for real evidence screenshots.

The system uses **AWS SAM / CloudFormation** to provision resources from `infra/template.yaml`. Console pages are for observing and verifying stack-managed resources; do not manually create duplicate functions, tables, or buckets.

### Walkthrough

| Section | Instructions | Required output |
| --- | --- | --- |
| 5.4.1 | [Prepare the environment and authenticate]({{< relref "5-Workshop/5.4-AWS/5.4.1-preparation" >}}) | Correct revision, identity, region, and lab boundary |
| 5.4.2 | [Validate and package the application]({{< relref "5-Workshop/5.4-AWS/5.4.2-package" >}}) | Passing local checks and complete Lambda package |
| 5.4.3 | [Prepare the artifact bucket]({{< relref "5-Workshop/5.4-AWS/5.4.3-artifacts" >}}) | Private deployment bucket, encryption, and lifecycle |
| 5.4.4 | [Create and execute a change set]({{< relref "5-Workshop/5.4-AWS/5.4.4-deploy" >}}) | Reviewed change set, completed stack, and Outputs |
| 5.4.5 | [Verify DynamoDB, S3, and IAM]({{< relref "5-Workshop/5.4-AWS/5.4.5-data-access" >}}) | Table/index/stream, private CVs, and scoped permissions |
| 5.4.6 | [Initialize the lab and open the website]({{< relref "5-Workshop/5.4-AWS/5.4.6-application" >}}) | Lab accounts, Function URL, web and API on one origin |
| 5.4.7 | [Inspect asynchronous review]({{< relref "5-Workshop/5.4-AWS/5.4.7-worker" >}}) | Mapping, retries, failure queue, and review state |
| 5.4.8 | [Run end-to-end checks]({{< relref "5-Workshop/5.4-AWS/5.4.8-end-to-end" >}}) | A synthetic CV traced through the application and AWS |
| 5.4.9 | [Monitor and troubleshoot]({{< relref "5-Workshop/5.4-AWS/5.4.9-operations" >}}) | Logs, alarms, limits, rollback, and production retirement reference |

### Scope and configuration

This guide uses **Asia Pacific (Singapore), `ap-southeast-1`**. A fresh lab is named `jd-match-cv-workshop`; the existing deployment is `jd-match-cv-demo`. Work only in the approved environment. Resource changes, IAM changes, seeding, and write tests require scope and cost review before execution.

| Component | Template configuration |
| --- | --- |
| API Lambda and Function URL | Node.js 22, 512 MB, x86_64, 30-second timeout; `AuthType: NONE`, application session and authorization checks |
| DynamoDB | On-demand, `key` partition key, `scope` and `secondary` GSIs, `expires` TTL |
| CV/logo S3 | Private, Block Public Access, SSE-S3, BucketOwnerEnforced, TLS-only |
| Review worker | `EnableAsyncReview=true`; 512 MB, x86_64, 60-second timeout; separate IAM role |
| DynamoDB Streams | `KEYS_ONLY`; mapping filters application INSERT events with `application:` prefix |
| SQS | Mapping failure destination, 14-day retention, SQS-managed encryption |
| CloudWatch | Two log groups with seven-day retention; three alarms for errors, backlog, and failed records |

CloudFront, API Gateway, VPC, NAT Gateway, Cognito, and NLP are outside this version. The API Lambda serves both frontend and API traffic.

### Reading the evidence

Production screenshots from **30 November 2026** document observed state; they do not replace instructions or prove a new run. The **“to be added”** notes in 5.4.1–5.4.2 mark missing terminal captures for tool versions and packaging results. Narrow/portrait screenshots retain their original aspect ratio; turquoise rectangles appear only on selected images with clearly identifiable targets. Recapture at desktop viewport, retain context, redact sensitive data, and use synthetic data. Exclude passwords, access keys, tokens, cookies, and personal CVs.

The **30 November 2026** record confirms the existing stack is `UPDATE_COMPLETE`, both Lambda package hashes match, and 16 public/guest checks passed. A later run recorded a synthetic PDF through S3, DynamoDB, the review worker and an HR status update; run 2 confirmed the candidate saw the update and one in-app notification. **E2E acceptance remains PARTIAL:** HR's original CV download returned a sign-in error. Cross-company access, email/SNS delivery, load, recovery and the running code hash versus the newer package remain unverified.

### References

- [Project AWS template](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/infra/template.yaml)
- [Repository deployment guide](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/DEPLOY-AWS.md)
- [30 November 2026 rollout record](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/AWS_ROLLOUT_2026-11-30.md)
- [Deploying with AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-deploy.html)
