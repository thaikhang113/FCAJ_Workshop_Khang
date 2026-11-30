---
title: "Inspect asynchronous review"
date: 2026-11-30T00:00:00+07:00
weight: 7
chapter: false
pre: " <b> 5.4.7. </b> "
---

### 1. Follow the actual flow

With `EnableAsyncReview=true`, the API stores the PDF in S3 and creates an application with `reviewState=pending`, a JD snapshot, and criteria snapshot. DynamoDB Streams emits INSERT. A mapping filters `application:` keys and invokes the worker. It reads the item and CV, compares against the snapshot, and sets `reviewState` to `completed` or `manual`, with `reviewedAt`.

Review state is separate from recruitment workflow status. Scoring does not automatically hire or reject candidates. This worker handles PDFs; DOCX needs human review. Matching uses keywords/rubric, not NLP or OCR.

### 2. Verify the worker and trigger

Follow **CloudFormation → Resources → ReviewWorker**, then **Lambda → Configuration → Triggers** and the DynamoDB event source mapping.

| Property | Template value |
| --- | --- |
| Handler / Runtime | `backend/review-worker.handler` / Node.js 22 |
| Memory / Timeout / Architecture | 512 MB / 60 seconds / x86_64 |
| Mapping state | Enabled |
| Source | Correct JobTable stream, `KEYS_ONLY` |
| Starting position | `TRIM_HORIZON` |
| Batch size / Parallelization factor | 1 / 1 |
| Filter | `eventName=INSERT`, `application:` key prefix |
| Retry attempts / Maximum record age | 3 / 3,600 seconds |
| Response types | `ReportBatchItemFailures` |
| On-failure destination | ReviewFailureQueue |

**Image 5.4.7-A — observed worker, trigger and retry settings.**

1. Open `jd-match-cv-demo-review` → **Code**: Node.js **22.x**, `backend/review-worker.handler`, **x86_64**.
2. **Configuration → General configuration** shows **512 MB / 60 seconds**.
3. Under **Triggers**, expand DynamoDB **Details**. State is **Enabled**, last processing result **OK**. Compare INSERT/application filtering, batch 1, retry 3, max age 3600, partial failures and the failure destination with the table above.

![Worker runtime](../../../images/jd-match-cv/e2e-2026-11-30/26-worker-runtime.jpg)

![Worker memory và timeout / Worker memory and timeout](../../../images/jd-match-cv/e2e-2026-11-30/27-worker-general-configuration.jpg)

![DynamoDB trigger Enabled](../../../images/jd-match-cv/e2e-2026-11-30/28-worker-trigger.jpg)

![Retry và SQS failure destination / Retry and failure destination](../../../images/jd-match-cv/e2e-2026-11-30/29-worker-retry-destination.jpg)

### 3. Verify the failure destination

Open `ReviewFailureQueueUrl` under **SQS → Queues → stack queue → Configuration / Monitoring**. Verify 14-day retention, SQS-managed encryption, and TLS-only policy.

This queue receives mapping failure information after the retry/record-age policy; it is **not the CV processing input queue**. Messages can contain stream reference metadata rather than CV content or a complete replayable record. Do not purge or replay them blindly.

**Image 5.4.7-B — existing failure queue.**

1. In **SQS → Queues**, select `jd-match-cv-demo-ReviewFailureQueue-…` for the stack.
2. The captured list shows **Messages available = 0**, **Messages in flight = 0**. This is a snapshot, not a failure/recovery drill.
3. **Configuration** shows **14-day** retention. No messages were polled, purged or sent.

![SQS: số message tại lần thu / SQS message snapshot](../../../images/jd-match-cv/e2e-2026-11-30/36-sqs-queue-list.jpg)

![SQS retention 14 ngày / SQS 14-day retention](../../../images/jd-match-cv/e2e-2026-11-30/37-sqs-configuration.jpg)

### 4. Prepare E2E correlation

Record the time and open **Lambda → Monitor → View CloudWatch logs** for the worker before the next section's synthetic submission. Correlate the application item, `fileKey`, criteria version, and final state afterward. API and worker invocations have separate request IDs.

**Acceptance:** a correct mapping and worker processing the submitted test PDF. Enabled mapping or an empty queue without a test application is insufficient. The 30 November capture includes a completed item, matching S3 checksums and a worker invocation in the same time window; see 5.4.8-C. Failure/retry/recovery drills remain unperformed.

### References

- [Lambda with DynamoDB Streams](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html)
- [DynamoDB event-source errors](https://docs.aws.amazon.com/lambda/latest/dg/services-dynamodb-errors.html)
- [Project worker](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/backend/review-worker.mjs)
