---
title: "Set up asynchronous CV review"
date: 2026-11-30T00:00:00+07:00
weight: 6
chapter: false
aliases: ["/5-workshop/5.4-aws/5.4.7-worker/"]
pre: " <b> 5.4.6. </b> "
---

### 1. Enable the flow when creating the stack

In [5.4.3]({{< relref "5-Workshop/5.4-AWS/5.4.3-deploy" >}}), **EnableAsyncReview=true** tells CloudFormation to create and connect the flow. If you skipped it and the **ReviewWorkerName** and **ReviewFailureQueueUrl** outputs are absent, open **CloudFormation → lab stack → Update stack**. Choose a direct update and **Use existing template**, set **EnableAsyncReview** to **true**, review the changes, choose **Submit**, and wait for **UPDATE_COMPLETE** before submitting the PDF.

| Step | What the template connects |
| --- | --- |
| 1 | A candidate submits a PDF. The API creates an application with review state **pending** when asynchronous review is needed. |
| 2 | DynamoDB Streams sends **INSERT** events with an **application:** key to the **stack name + -review** Lambda. |
| 3 | The worker reads the PDF from S3, applies the rubric and updates the application to **completed** or **manual**. |
| 4 | Records that exhaust retries go to SQS. Use CloudWatch when debugging failures. |

### 2. Confirm the connection

In **CloudFormation → application stack → Outputs → ReviewWorkerName**, find the worker name. Open **Lambda → Functions → worker → Configuration → Triggers**. The **DynamoDB** trigger should be **Enabled**.

![Configuration tab, Triggers in the left menu, and the DynamoDB trigger's Enabled state](../../../images/jd-match-cv/workshop/annotated/5-4-6-lambda-trigger-enabled.png)

Next: [5.4.7 — Submit a PDF and try the recruiter workflow]({{< relref "5-Workshop/5.4-AWS/5.4.7-end-to-end" >}}).
