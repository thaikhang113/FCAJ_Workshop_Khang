---
title: "Read the lab resource names and URL"
date: 2026-12-01T00:00:00+07:00
weight: 4
chapter: false
aliases: ["/5-workshop/5.4-aws/5.4.5-data-access/"]
pre: " <b> 5.4.4. </b> "
---

In **CloudFormation → Stacks**, select your new application stack and open **Outputs**. Copy these entries from the **Value** column:

| Key | Purpose |
| --- | --- |
| **TableName** | DynamoDB table to load with sample data. |
| **CvBucketName** | Private bucket where the website stores CVs and logos. |
| **FunctionUrl** | HTTPS address of the website you deployed. |
| **ReviewWorkerName**, **ReviewFailureQueueUrl** | Worker name and failure queue URL when async review is enabled. |

![Location of the Outputs tab and its keys](../../../images/jd-match-cv/workshop/annotated/5-4-3-b-app-stack-outputs.png)

Keep this tab open and go to [5.4.5 — Load data and open the site]({{< relref "5-Workshop/5.4-AWS/5.4.5-application" >}}).
