---
title: "Load sample data and open the AWS site"
date: 2026-11-30T00:00:00+07:00
weight: 5
chapter: false
aliases: ["/5-workshop/5.4-aws/5.4.6-application/"]
pre: " <b> 5.4.5. </b> "
---

### 1. Open CloudShell in the browser

The AWS Console does not have an application-specific seed form. Use the project script in **AWS CloudShell** to create sample jobs, companies and two test accounts before opening the website.

In the **AWS Console**, use the same account you used to create the stack and select the **Asia Pacific (Singapore)** Region. In the toolbar, click the **CloudShell (>_)** icon just to the left of the notification bell.

![CloudShell icon to the left of the notification bell on the AWS Console toolbar](../../../images/jd-match-cv/workshop/annotated/5-4-5-cloudshell-toolbar.png)

CloudShell runs on AWS and cannot access folders on your Windows machine, such as `D:\FCJ\Match-JD-CV`. Keep your existing clone on the D: drive. `~/Match-JD-CV-lab` is a separate directory in CloudShell for running the seed script.

Run the commands below one at a time in **CloudShell**. If you already cloned **Match-JD-CV** to `~/Match-JD-CV-lab` in CloudShell, skip `git clone` and start with `cd`.

```bash
git clone https://github.com/HauTrungThanh/Match-JD-CV.git ~/Match-JD-CV-lab
```

```bash
cd ~/Match-JD-CV-lab
```

```bash
git switch --detach 0dd11ef787d884475cca59b8dee3d38e0ce78331
```

```bash
npm ci --omit=dev --ignore-scripts
```

### 2. Load the sample data

The script expects a named profile. These two commands create a temporary configuration that uses the permissions of the active console session. They require no access keys to be copied, pasted or created:

```bash
mkdir -p .local
```

```bash
printf '[profile jdmatch-cloudshell]\ncredential_process = env -u AWS_PROFILE -u AWS_DEFAULT_PROFILE -u AWS_CONFIG_FILE aws configure export-credentials --format process\n' > .local/cloudshell-aws-config
```

Replace **YOUR_TABLE_NAME** and **YOUR_CV_BUCKET_NAME** with the values from **CloudFormation → Outputs**. The email must match **AdminEmail** from [5.4.3]({{< relref "5-Workshop/5.4-AWS/5.4.3-deploy" >}}). Run this only against your own lab resources.

```bash
AWS_CONFIG_FILE="$PWD/.local/cloudshell-aws-config" AWS_PROFILE=jdmatch-cloudshell AWS_REGION=ap-southeast-1 node scripts/seed-aws.mjs --table 'YOUR_TABLE_NAME' --bucket 'YOUR_CV_BUCKET_NAME' --admin-email 'hr.admin@jdmatch.example' --seed-demo
```

Wait for **seeded: true** and a positive **jobs** count. For DynamoDB permission errors, ask the administrator to grant read and write access to the lab table for your console session.

### 3. Get the sample accounts and open the website

In the CloudShell seed output, find **`accessFile`** and copy the full path shown there, in the form `.../app-access.json`. Then choose **Actions → Download file**, paste the copied path into the **file path field**, and click **Download**. Use the actual path from the output, including the folders before `app-access.json`.

Open the `app-access.json` file you just downloaded in the **Downloads** folder. In the file, find the credentials for your role:

- **Candidate:** find `candidate` and copy its `email` and `password` values.
- **HR:** find `recruiter` and copy its `email` and `password` values.

When signing in to the website, enter those values in **Email** and **Mật khẩu** (Password) on the **Đăng nhập** (Sign in) form.

Return to **CloudFormation → application stack → Outputs** and click **FunctionUrl** to open the website. Check that the site loads and the sample data is visible.

Optional reading: [5.4.6 — CV processing flow]({{< relref "5-Workshop/5.4-AWS/5.4.6-worker" >}}) and [5.4.7 — End-to-end testing]({{< relref "5-Workshop/5.4-AWS/5.4.7-end-to-end" >}}).
