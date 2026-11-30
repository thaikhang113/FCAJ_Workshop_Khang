---
title: "Prerequisites"
date: 2026-11-30T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### Prerequisites

- Git; Node.js 22.13+ (project record: 22.23.5); npm; PowerShell on Windows.
- Hugo extended 0.134.3 for this report, separately from the Node application.
- Local demo needs no AWS credentials. Use fictional jobs and synthetic CVs, not personal documents.
- For an approved AWS lab: an AWS account, Singapore region ap-southeast-1, AWS CLI v2, SAM CLI, an authorized temporary deployment identity, and a reviewed budget. An IAM Identity Center profile may be used if configured; the deployment record used aws login, not a verified SSO setup.
- Deployment needs CloudFormation/IAM/Lambda/DynamoDB/S3/CloudWatch/SQS actions scoped for the templates. Runtime roles and deployment permissions differ. Do not grant wildcard administrator access as a shortcut or commit credentials.

### Source and environment

The report pins source commit 2390f68. A later main revision may behave differently. AWS W62 used application code 5f3bf15; a new deployment is not a byte-for-byte replay of that release unless that revision is packaged.

Use the clone/check-out commands on the next page. Inspect package.json, backend/lambda.mjs, backend/review-worker.mjs, backend/storage/aws-store.mjs, and infra/template.yaml before changing infrastructure.

### Security boundary

Function URL is public at the transport layer (AuthType NONE). The API must validate session, role, origin on mutations, and company/document ownership. Knowing the URL is not authorization. S3 remains private with Block Public Access, SSE-S3 and TLS-only policy. Do not include real CVs, cookies, passwords, access keys, environment dumps, or login cache in screenshots.

### References

- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [AWS SAM deployment](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-deploy.html)
- [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Temporary CLI sign-in](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)
- [IAM Identity Center profiles](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)
