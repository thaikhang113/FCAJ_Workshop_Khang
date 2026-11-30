---
title: "Monitor and troubleshoot"
date: 2026-11-30T00:00:00+07:00
weight: 9
chapter: false
pre: " <b> 5.4.9. </b> "
---

### 1. Collect logs and metrics for the test window

Open **Lambda → Functions → API/worker → Monitor → View CloudWatch logs**. Select the test time window and relevant stream. Record request ID, safe error information, Duration, Billed Duration, Memory Size, Max Memory Used, and Init Duration when present. Missing Init Duration alone does not prove every invocation was warm.

The template creates `/aws/lambda/<stack>-api` and `/aws/lambda/<stack>-review` with seven-day retention. Use redacted evidence; do not log entire CVs, cookies, or request bodies for screenshots.

**Image 5.4.9-A — worker logs in the synthetic submission window.**

1. Open `/aws/lambda/jd-match-cv-demo-review`; retention shows **1 week**.
2. Open stream `2026/11/30/[$LATEST]c24c9eb5f28c43c3ad81ee53cca0e2c9`.
3. Read START **04:32:20.856Z**, END/REPORT **04:32:21.951Z**, RequestId `de1ee79c-5491-4f67-8bbd-0f2e616e7751`. Duration **1094.68 ms**, Billed **1583 ms**, Max Memory **122 MB**, Init **487.85 ms**.
4. Correlate the item in 5.4.8: `reviewedAt=04:32:21.891Z`, `reviewState=completed`. Successful logs contain no application ID; this is data/time correlation, not a distributed trace. An API REPORT for the same window was not captured in this image set.

![Retention và log stream / Retention and log stream](../../../images/jd-match-cv/e2e-2026-11-30/30-worker-log-streams.jpg)

![Worker START END REPORT](../../../images/jd-match-cv/e2e-2026-11-30/31-worker-invocation-log.jpg)

### 2. Inspect the alarms

Open **CloudWatch → Alarms → All alarms** and filter by stack name.

| Alarm name suffix | Template threshold |
| --- | --- |
| `review-errors` | Lambda Errors Sum > 0, one 300-second period |
| `review-backlog` | IteratorAge Maximum > 120,000 ms, three 60-second periods |
| `review-dead-letters` | SQS ApproximateNumberOfMessagesVisible Maximum > 0, one 60-second period |

`TreatMissingData=notBreaching` does not prove successful traffic. Partial batch failures also require backlog, queue, and application-state checks, not only Errors. These alarms have no AlarmActions, so they do not automatically send email. Budget alerts are separate.

**Image 5.4.9-B — observed alarms and notification limit.**

1. Filter `jd-match-cv-demo` under **CloudWatch → Alarms**.
2. Inspect `review-errors`, `review-backlog` and `review-dead-letters`; all were **OK** during capture.
3. **Details → Actions** shows **No actions**. Automated incident notification is incomplete until a recipient/action and delivery check are configured.

![CloudWatch alarm và ngưỡng / Alarm and threshold](../../../images/jd-match-cv/e2e-2026-11-30/38-cloudwatch-error-alarm.jpg)

![Ba alarm OK, No actions / Three OK alarms, no actions](../../../images/jd-match-cv/e2e-2026-11-30/annotated/39-cloudwatch-three-alarms-annotated.jpg)

### 3. Troubleshoot by layer

| Symptom | Inspect first | Response |
| --- | --- | --- |
| Expired CLI / deployment AccessDenied | Identity, profile, region, session, deploy permissions | Sign in again or request scoped permissions; no account-wide wildcard shortcut |
| Stack rollback | First relevant resource error, name collision, quota | Fix the cause and review the next change set |
| API data failure in new lab | Seed/table/AdminEmail and API role | Do not overwrite shared data or expose passwords |
| API transaction failure | Item actions/ConditionCheckItem and concurrency conditions | Inspect policy and logs; preserve concurrency checks |
| Pending CV | Async flag, mapping/filter, stream, worker logs, S3 GetObject | Fix cause; check record availability before recovery |
| Manual CV | Readable text and document format | Human review; not automatically an infrastructure fault |
| Failure queue message | Error, record age, source item | Preserve investigation data; metadata is not a replayable CV payload |

### 4. Costs, rollback, and production retirement

Use **Billing and Cost Management → Budgets / Cost Explorer** after data refresh. The existing account's USD 5 budget is an alert, not a spending cap. This template does not create a new lab budget. State account/region scope and billing delay with any cost result.

If an update breaks acceptance checks, restore the preserved code/template through the reviewed rollback plan while retaining application data. Code rollback does not restore changed data. Verify old packages still exist despite the artifact bucket's 30-day lifecycle.

Section [Production resource retirement]({{< relref "5-Workshop/5.6-Cleanup" >}}) documents a retirement sequence for `jd-match-cv-demo`; **it is a note only, and no resources were deleted for this workshop**. Proceed only after the owner approves the service shutdown window, data retention, and deletion scope. Retained buckets, objects, logs, and alarms can continue to incur charges.

**Acceptance:** logs/metrics tied to the test, understood error and recovery limits, and recorded retained resources. Historical measurements and costs remain under [Verification, monitoring, and costs]({{< relref "5-Workshop/5.5-Verification" >}}).

### References

- [Viewing Lambda logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs-view.html)
- [CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [Deleting a CloudFormation stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-delete-stack.html)
