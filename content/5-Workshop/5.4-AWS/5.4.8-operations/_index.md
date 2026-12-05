---
title: "Troubleshoot the lab deployment"
date: 2026-11-30T00:00:00+07:00
weight: 8
chapter: false
aliases: ["/5-workshop/5.4-aws/5.4.9-operations/"]
pre: " <b> 5.4.8. </b> "
---

### 1. Start with the symptom

| What do you see? | Where to go and what to do |
| --- | --- |
| Console or CloudShell session expires | Sign in again, check the account, select **Asia Pacific (Singapore)** and reopen CloudShell. |
| Stack creation fails | Open **CloudFormation → lab stack → Events**. Read the first failing resource's reason. Fix permissions, duplicate names or quota issues before retrying. If the first create attempt ended in **ROLLBACK_COMPLETE**, delete the failed lab stack or use a new lab name. |
| Site opens but jobs are missing or the API fails | Check **seeded: true**, confirm **TableName** and **CvBucketName** belong to your stack and use the same recruiter email as **AdminEmail**. |
| PDF review is still pending | In **Lambda → worker → Configuration → Triggers**, confirm DynamoDB is **Enabled**. In **SQS → Queues**, use **ReviewFailureQueueUrl** to find the failure queue and check for failed records. |

### 2. Read the logs for your attempt

In **CloudWatch → Logs → Log groups**, look for **/aws/lambda/** followed by **stack name + -api** for site/API failures or **stack name + -review** for PDF processing. Open a log stream around the time of your test, then read **Log events**. **START/END** shows an invocation; look for the relevant error and match it to the application result.

![Where to read event times and messages](../../../images/jd-match-cv/workshop/annotated/5-4-9-log-events.png)

### 3. Confirm the exact record if needed

Open **DynamoDB → Explore items**, select **TableName**, then select **Scan**. Add a **String** filter on **key** with **Begins with** and the value **application:**. Select **Run**. Open the item that matches the listing and time recorded in [5.4.7]({{< relref "5-Workshop/5.4-AWS/5.4.7-end-to-end" >}}). In the JSON string stored in **value**, match **jobId**, **submittedAt**, **reviewState** and **reviewedAt**. Use **Cancel** to leave the viewer.

Record the results in [5.5 — Acceptance checks]({{< relref "5-Workshop/5.5-Verification" >}}), then [clean up the lab]({{< relref "5-Workshop/5.6-Cleanup" >}}).
