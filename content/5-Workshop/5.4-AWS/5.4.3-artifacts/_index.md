---
title: "Prepare the artifact bucket"
date: 2026-11-30T00:00:00+07:00
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
---

### 1. Separate deployment and application storage

The artifact bucket holds SAM packages and templates. The CV/logo bucket holds application data. Their permissions and lifecycles differ; do not place deployment packages in the CV bucket.

Reuse an approved artifact bucket in the same region when available. This command is only for a **new approved lab** and can create billable resources:

```powershell
aws cloudformation deploy --template-file infra/artifacts.yaml --stack-name jd-match-cv-workshop-artifacts --region ap-southeast-1 --profile jdmatch-deploy
```

### 2. Follow CloudFormation

1. In Singapore, open **CloudFormation → Stacks → jd-match-cv-workshop-artifacts**.
2. Check **Events** and investigate failures before retrying.
3. Under **Resources**, follow the physical ID of `ArtifactBucket`.
4. Save the **Outputs → ArtifactBucketName** value for SAM deployment.

**Image 5.4.3-A — existing artifact stack, captured 30 November 2026.**

1. Select `jd-match-cv-artifacts` in **CloudFormation → Stacks**.
2. **Stack info** shows `CREATE_COMPLETE`.
3. Open **Outputs** and record `ArtifactBucketName = jd-match-cv-artifacts-artifactbucket-sqs4pf02mhog`. This stores deployment packages, not CVs. A separate Resources screenshot was not captured.

![Trạng thái stack artifact / Artifact stack status](../../../images/jd-match-cv/e2e-2026-11-30/51-artifact-stack-overview.jpg)

![Output bucket artifact / Artifact bucket output](../../../images/jd-match-cv/e2e-2026-11-30/annotated/52-artifact-stack-output-annotated.jpg)

### 3. Verify S3 properties

Open **S3 → artifact bucket → Permissions / Properties / Management**.

| Property | Expected from `infra/artifacts.yaml` |
| --- | --- |
| Block Public Access | All four settings enabled |
| Object Ownership | Bucket owner enforced |
| Default encryption | SSE-S3, AES256 |
| Bucket policy | Deny requests without TLS |
| Lifecycle | Expire objects after 30 days; abort incomplete multipart uploads after one day |
| CloudFormation policy | `DeletionPolicy: Retain`, `UpdateReplacePolicy: Retain` |

**Image 5.4.3-B — observed artifact bucket settings.**

1. Open the Output bucket and **Permissions**; **Block all public access** is **On**.
2. Open **Properties → Default encryption**; record **SSE-S3**.
3. Open **Management → Lifecycle rules** and the enabled rule. Objects expire after **30 days**, and incomplete multipart uploads are aborted after **one day**. No rule was changed for capture.

![Artifact: chặn public / Artifact public access block](../../../images/jd-match-cv/e2e-2026-11-30/41-artifact-public-access.jpg)

![Artifact: mã hóa / Artifact encryption](../../../images/jd-match-cv/e2e-2026-11-30/42-artifact-encryption.jpg)

![Artifact: lifecycle 30 ngày / Artifact lifecycle](../../../images/jd-match-cv/e2e-2026-11-30/40-artifact-lifecycle.jpg)

**Acceptance:** correct account/region, private bucket, lifecycle, and usable output. Retain can leave billable storage after stack deletion. Lifecycle can also expire rollback packages; record retention needs before updating a live system.

### References

- [Project artifact template](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/infra/artifacts.yaml)
- [S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
