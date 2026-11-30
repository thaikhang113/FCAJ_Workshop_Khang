---
title: "Prepare the environment and authenticate"
date: 2026-11-30T00:00:00+07:00
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

### 1. Prepare source and tools

Use a separate checkout to preserve ongoing development. This revision is the report's source reference, not the previously deployed W62 package.

```powershell
git clone https://github.com/HauTrungThanh/JD-Match-Cv.git JD-Match-Cv-workshop
Set-Location JD-Match-Cv-workshop
git switch --detach 2390f6897a3f830c53497370ea0a9df41a280e0e
git status --short
git rev-parse HEAD
node --version
npm.cmd --version
aws --version
sam --version
```

Use Node.js 22.13 or newer. Install missing CLI tools from official sources. On the project machine, `. .\scripts\aws-env.ps1` loads configured tool paths; tools in Temp might have been removed.

**Verified tool versions (30/11/2026 on AWS CloudShell):**
```text
commit:  2390f6897a3f830c53497370ea0a9df41a280e0e
git:     2.50.1
node:    v22.14.0 (npm 10.9.2)
aws-cli: 2.41.0
sam-cli: 1.166.2
```

### 2. Authenticate with temporary credentials

For an organization-provided IAM Identity Center configuration, run `aws configure sso --profile jdmatch-deploy` once, then:

```powershell
aws sso login --profile jdmatch-deploy
```

Enter the supplied Start/Issuer URL, SSO region, account, and permission set directly in the configuration flow. SSO region can differ from application region. Preserve existing profiles until the intended identity is confirmed.

The recorded deployment used AWS CLI Console sign-in, not SSO. To continue that specific project configuration:

```powershell
. .\scripts\aws-env.ps1 -ProjectCredentials
aws login --profile jdmatch-deploy --region ap-southeast-1
```

`aws login` requires a CLI version supporting the documented sign-in flow. If unavailable, verify the tool version and approved authentication method; do not create a root access key as a workaround.

### 3. Verify the boundary

```powershell
aws sts get-caller-identity --profile jdmatch-deploy --region ap-southeast-1
```

Check account and identity privately. In the Console select **Asia Pacific (Singapore) → CloudFormation → Stacks**. Distinguish existing resources from the new `jd-match-cv-workshop` lab. Do not substitute a live stack without reviewing an update plan.

**Image 5.4.1-B — existing Singapore stacks, captured 30 November 2026.**

1. Open **CloudFormation** in **Asia Pacific (Singapore)**.
2. Open **Stacks** with the **Active** filter. This run lists `jd-match-cv-demo` and `jd-match-cv-artifacts`.
3. Verify names before opening a stack. This is an existing environment, not a fresh lab deployment.

![Danh sách stack hiện có / Existing stacks](../../../images/jd-match-cv/e2e-2026-11-30/50-stack-list.jpg)

**Acceptance:** correct revision, working tools, valid session, approved deployment permissions, lab scope, and budget. No resources are created in this step.

### References

- [Install AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [Install AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html)
- [Configure IAM Identity Center](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)
- [AWS CLI Console sign-in](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)
