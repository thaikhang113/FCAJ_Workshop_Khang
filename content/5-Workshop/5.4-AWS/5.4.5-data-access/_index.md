---
title: "Verify DynamoDB, S3, and IAM"
date: 2026-11-30T00:00:00+07:00
weight: 5
chapter: false
pre: " <b> 5.4.5. </b> "
---

### 1. Verify DynamoDB

Follow **CloudFormation → Resources → JobTable**, then inspect the table in DynamoDB.

| Location | Expected value |
| --- | --- |
| Overview / General information | Active table, String partition key `key` |
| Capacity | On-demand (`PAY_PER_REQUEST`) |
| Indexes | Active `scope` and `secondary` GSIs, same-named String keys, `ALL` projection |
| Additional settings / TTL | `expires` attribute; status transitions can take time |
| Exports and streams | `KEYS_ONLY` stream when async is enabled |

Do not manually rename keys or create extra indexes to match a screenshot. Record differences and review the stack configuration.

**Image 5.4.5-A — stack DynamoDB configuration, captured 30 November 2026.**

1. Open `jd-match-cv-demo` and **Settings**: String key `key`, **On-demand** capacity. Console shows **PITR Off**; backup/restore remains unverified.
2. **Indexes** lists Active `scope` and `secondary` GSIs.
3. **Exports and streams** shows **Key attributes only** (`KEYS_ONLY`), with the worker trigger **Enabled / OK**. TTL on `expires` was observed On. Do not inspect users or sessions.

![DynamoDB Settings và PITR Off / DynamoDB Settings and PITR Off](../../../images/jd-match-cv/e2e-2026-11-30/18-dynamodb-settings.jpg)

![Hai GSI Active / Both GSIs Active](../../../images/jd-match-cv/e2e-2026-11-30/19-dynamodb-indexes.jpg)

![Stream KEYS_ONLY và trigger / KEYS_ONLY stream and trigger](../../../images/jd-match-cv/e2e-2026-11-30/20-dynamodb-stream.jpg)

### 2. Verify private CV/logo storage

Open the `CvBucketName` output bucket. Check all four Block Public Access settings, Bucket owner enforced ownership, and the TLS-only policy under **Permissions**. Check SSE-S3/AES256 under **Properties**.

The application creates `cv/` and `logos/` prefixes when writing objects; an empty bucket need not show them. CV downloads go through application authorization. Do not make the bucket public to enable HR downloads. No objects before seeding/uploading is not a deployment failure.

**Image 5.4.5-B — private CV bucket and encrypted sample object.**

1. Open `jd-match-cv-demo-cvbucket-msge9gz7gkvk` from `CvBucketName`.
2. Under **Permissions**, **Block all public access = On**.
3. Open the synthetic CV object → **Properties → Server-side encryption settings**: **SSE-S3**. This verifies encryption of the actual object; it does not prove an unauthorized-access test or a full bucket-policy capture.

![Bucket CV chặn public / CV bucket blocks public access](../../../images/jd-match-cv/e2e-2026-11-30/25-s3-block-public-access.jpg)

![CV giả: SSE-S3 và CRC32 / Synthetic CV encryption and CRC32](../../../images/jd-match-cv/e2e-2026-11-30/24-s3-object-encryption.jpg)

### 3. Verify execution roles

Open **Lambda → API function → Configuration → Permissions → Execution role** and inspect its IAM policy. Repeat for the worker.

| Role | Expected scope |
| --- | --- |
| API | Table Get/Put/Update/Delete/ConditionCheckItem; Query both known GSIs; Get/Put/Delete under `cv/*` and `logos/*`; own logs |
| Worker | Table Get/Update; stream reads; Get under `cv/*`; SendMessage to its failure queue; own logs |

The worker's `dynamodb:ListStreams` uses Resource `*` with a region condition in the template; it does not justify wildcard access for other actions. Runtime roles and HR login permissions serve different purposes. Company, application, and CV access also require backend authorization.

**Image 5.4.5-C — separate runtime roles.**

1. Follow the API **Lambda → Configuration → Permissions** execution role into IAM. Expand `ApiDataAccess`; it includes `dynamodb:ConditionCheckItem`.
2. Repeat for `ReviewWorkerRole` and expand `ReviewOnly`.
3. The worker policy read grants Get/Update on the table, reads on its stream, `s3:GetObject` under `cv/*`, SendMessage to its failure queue and its own logs. `ListStreams` uses `Resource="*"` with `aws:RequestedRegion=ap-southeast-1`. Screenshots show the visible preview portions; this is not a full security audit.

![API: policy ApiDataAccess / API policy](../../../images/jd-match-cv/e2e-2026-11-30/35-api-iam-policy.jpg)

![Worker: role riêng / Separate worker role](../../../images/jd-match-cv/e2e-2026-11-30/53-worker-iam-policy.jpg)

![Worker: statement DynamoDB / Worker DynamoDB statements](../../../images/jd-match-cv/e2e-2026-11-30/55-worker-policy-statements.jpg)

**Acceptance:** correct table/index/stream, private S3, and separate scoped roles. Console checks verify configuration; E2E checks verify actual access.

### References

- [DynamoDB global secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)
- [DynamoDB Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html)
- [S3 encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingServerSideEncryption.html)
- [Lambda execution role](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)
