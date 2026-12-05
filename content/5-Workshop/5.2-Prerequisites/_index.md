---
title: "Prerequisites"
date: 2026-11-30T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### 1. Install the Windows tools

| Tool | Purpose |
| --- | --- |
| [Git](https://git-scm.com/downloads/win) | Clone the source |
| [Node.js 22 LTS](https://nodejs.org/en/download), from 22.13.0, with npm | Build and run the app on the same major runtime as Lambda |

Open a fresh **PowerShell** window after installing Git and Node.js/npm. Use File Explorer to create the ZIP, the AWS Console to deploy, and CloudShell to seed sample data.

### 2. Prepare your account and a sample CV

Use an AWS account authorized for lab resources. The console session needs deployment permissions for CloudFormation, S3, Lambda, DynamoDB, IAM, SQS and CloudWatch. Seeding requires CloudShell access and read and write permissions for the lab table. The Function URL is public; private app features still require sign-in.

Make a one-page fictional CV listing skills such as HTML, CSS, JavaScript and React. Export **cv-mau.pdf** with selectable text to exercise the worker. Use synthetic data, and [clean up the lab]({{< relref "5-Workshop/5.6-Cleanup" >}}) afterward.

Next: [5.3 — Run locally]({{< relref "5-Workshop/5.3-Local" >}}).
