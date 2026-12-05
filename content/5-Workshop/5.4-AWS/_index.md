---
title: "Deploy the website to AWS"
date: 2026-12-01T00:00:00+07:00
weight: 4
chapter: false
aliases: ["/5-workshop/5.4-aws/5.4.1-preparation/"]
pre: " <b> 5.4. </b> "
---

Use the **AWS Management Console** to create both stacks, upload the package to S3 and open the website. Local commands are only for cloning the source, running locally and preparing the package. Use **AWS CloudShell** in the console when you need to create sample listings and accounts.

### Before you begin: account and Region

Open the [AWS Management Console](https://console.aws.amazon.com/) and sign in to your assigned lab account. Check the account name in the top right. Open the Region menu next to it and choose **Asia Pacific (Singapore)**, **ap-southeast-1**. Use the same account and region in the console and CloudShell throughout the lab.

![AWS Console region menu showing Asia Pacific (Singapore)](../../images/jd-match-cv/workshop/annotated/5-4-1-console-singapore-region.png)

| Step | Task | Result |
| --- | --- | --- |
| 5.4.1 | [Build and package locally]({{< relref "5-Workshop/5.4-AWS/5.4.1-package" >}}) | ZIP with the Lambda code |
| 5.4.2 | [Create the deployment bucket]({{< relref "5-Workshop/5.4-AWS/5.4.2-artifacts" >}}) | Artifact stack reaches CREATE_COMPLETE |
| 5.4.3 | [Upload the ZIP and create the website stack]({{< relref "5-Workshop/5.4-AWS/5.4.3-deploy" >}}) | Application stack reaches CREATE_COMPLETE |
| 5.4.4 | [Read Outputs]({{< relref "5-Workshop/5.4-AWS/5.4.4-data-access" >}}) | Your lab table, CV bucket and URL |
| 5.4.5 | [Load data and open the site]({{< relref "5-Workshop/5.4-AWS/5.4.5-application" >}}) | Your website shows sample jobs |
| 5.4.6 | [CV review flow]({{< relref "5-Workshop/5.4-AWS/5.4.6-worker" >}}) | Worker is connected to DynamoDB Streams |
| 5.4.7 | [Run the scenario]({{< relref "5-Workshop/5.4-AWS/5.4.7-end-to-end" >}}) | Candidate submits a PDF and HR updates its status |
| 5.4.8 | [Troubleshoot]({{< relref "5-Workshop/5.4-AWS/5.4.8-operations" >}}) | Find the relevant Events and logs |

Screenshots from the team's AWS deployment show where to click. Always use resource names from your own stack.
