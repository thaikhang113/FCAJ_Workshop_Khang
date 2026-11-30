---
title: "Initialize the lab and open the website"
date: 2026-11-30T00:00:00+07:00
weight: 6
chapter: false
pre: " <b> 5.4.6. </b> "
---

### 1. Initialize a new lab

`AdminEmail` does not automatically create a password-backed account. An empty lab needs seeding before API acceptance checks. Run this write operation only against the approved dedicated lab, not an already initialized environment.

Read `TableName` and `CvBucketName` from Outputs. Replace `YOUR_APPROVED_CV_BUCKET` with the actual bucket output:

```powershell
$env:AWS_PROFILE = 'jdmatch-deploy'
$env:AWS_REGION = 'ap-southeast-1'
node scripts/seed-aws.mjs --table jd-match-cv-workshop --bucket YOUR_APPROVED_CV_BUCKET --admin-email hr.admin@jdmatch.example --seed-demo
```

Seed writes synthetic data and stores randomly generated application passwords in a protected local file. Never publish that access file. Repeated seed does not reset existing account passwords; a missing access file requires a separate recovery process. Do not enter AWS passwords into the application.

**Image 5.4.6-A — production catalogue, captured on 30 November 2026.** This run used the initialized environment without reseeding.

1. Open the stack's Function URL. The home page introduces job publishing, CV submission and HR review.

![JD Match CV production home page](../../../images/jd-match-cv/e2e-2026-11-30/01-public-home.jpg)

2. Click **Việc làm** in the navigation. Wait for the catalogue to load; the observed total was **54 positions**.
3. Enter a term in **Tìm việc làm**, or use the position, location and experience filters. Open a job card. This E2E run selected **Frontend Developer Intern / Mạch số Studio**.

![Loaded production filters and job catalogue](../../../images/jd-match-cv/e2e-2026-11-30/02-public-jobs.jpg)

### 2. Verify Lambda and its URL

1. Follow **CloudFormation → Resources → ApiFunction** to Lambda.
2. Check Node.js 22, x86_64, 512 MB, 30-second timeout, and successful update status.
3. Match **Configuration → Function URL** to `FunctionUrl` in Outputs.
4. Verify handler `backend/lambda.handler`. This function packages both frontend and API.
5. Open the URL, then browse jobs, companies, and a JD.

**Image 5.4.6-B — observed API configuration and Function URL.**

1. In `jd-match-cv-demo-api`, open **Code → Runtime settings**: Node.js **22.x**, handler `backend/lambda.handler`, **x86_64**.
2. **Configuration → General configuration** shows **512 MB**, **30-second** timeout.
3. **Function URL** matches the website opened above, with Auth type **NONE**. Backend authorization still governs private data. Do not open Environment variables.

![API runtime và handler / API runtime and handler](../../../images/jd-match-cv/e2e-2026-11-30/32-api-runtime.jpg)

![API memory và timeout / API memory and timeout](../../../images/jd-match-cv/e2e-2026-11-30/33-api-general-configuration.jpg)

![Function URL cùng origin / Same-origin Function URL](../../../images/jd-match-cv/e2e-2026-11-30/34-api-function-url.jpg)

### 3. Check public access boundaries

Guests can browse jobs and companies. GET `/api/jobs` and `/api/companies` expose public data. Profile, CV, application, and HR APIs require an appropriate session. In a private window, opening `/api/profile` or `/api/admin/jobs` without signing in should return HTTP 401 without private data.

`AuthType: NONE` makes the URL public at the AWS layer; the backend still enforces session and authorization. Do not make CV storage public or disable application auth for a demo. Local demo login buttons are not AWS authentication. Password-reset email requires separately configured delivery.

**Observed on 30 November 2026:** production home, catalogue and job details loaded; applying as a guest opened sign-in. The [illustrated candidate case]({{< relref "5-Workshop/5.4-AWS/5.4.8-end-to-end" >}}) submitted one synthetic PDF successfully. Lambda/Console settings are captured above; storage/worker correlation and HR limitations are recorded separately in 5.4.8.

### References

- [Lambda Function URLs](https://docs.aws.amazon.com/lambda/latest/dg/urls-configuration.html)
- [Project Lambda entry point](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/backend/lambda.mjs)
- [Project seed script](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/scripts/seed-aws.mjs)
