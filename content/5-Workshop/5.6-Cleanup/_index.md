---
title: "Lab resource cleanup"
date: 2026-11-30T00:00:00+07:00
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## 1. Scope and warning

This guide applies only to a **disposable, isolated lab** with stacks `jd-match-cv-workshop` and `jd-match-cv-workshop-artifacts` in `ap-southeast-1`. These are the documented lab names; this does not confirm that either stack exists. The demo currently uses `jd-match-cv-demo` and `jd-match-cv-demo-artifacts`.

> **Stop before any deletion.** Confirm the AWS account, Region, both stack names, resource ownership, data to retain, and remaining cost. Continue only if the stacks belong to an isolated lab, serve no users, and are approved for deletion. Never select the demo/production stacks.

Steps below are **instructions only**, not evidence that cleanup ran. This page does not perform or confirm AWS deletion.

## 2. Inventory before cleanup

### Step 1 — Open the correct stack

1. Sign in to AWS Console using an authorized identity. Select **Asia Pacific (Singapore), `ap-southeast-1`**.
2. Open **CloudFormation → Stacks**. Find the exact stack `jd-match-cv-workshop` and open **Stack info**.
3. Compare name, Region, status, last update, and Tags with the lab record. Stop if account, owner, or stack differs from the expected lab.

**Evidence to add — `MISSING EVIDENCE`:** a real Console capture showing the lab stack, Region, and tags with sensitive data redacted. No suitable capture exists; current Cleanup-folder stack image belongs to a different sample lab.

### Step 2 — Record resources and dependencies

1. In the app stack, capture/record **Resources**, **Outputs**, and **Events**. Open **Template** or **Template tab** to review each resource's `DeletionPolicy` and `UpdateReplacePolicy`. Do not infer policy from a resource name.
2. Repeat for `jd-match-cv-workshop-artifacts`. Use the `ArtifactBucketName` output to identify the bucket; do not guess its physical ID.
3. Using verified logical/physical IDs, inspect resources deployed by the template: Lambda and Function URL, DynamoDB, S3, DynamoDB Streams/event source mappings, SQS, CloudWatch, and IAM. Check each service in the correct Region; IAM is global.
4. Record retained resources, shared resources, and remaining dependencies. A stack disappearing does not prove that every resource disappeared.

**Evidence to add — `MISSING EVIDENCE`:** the actual lab stack's Resources, Outputs, Events, and template policies. No cleanup-lab captures exist; do not use Route 53, stack, or bucket screenshots from the sample workshop.

## 3. Decide which data to retain

### Step 3 — Set retention before deletion

1. The data owner decides which lab data to retain or delete. Review CVs, applications, DynamoDB tables, S3 objects, logs, queues, and artifacts needed for audit/rollback.
2. Verify PITR, backups, S3 Versioning, and Object Lock on the lab resources before choosing a method. Existing demo evidence records DynamoDB PITR as **Off**; that does not establish the lab's state.
3. The lab's export/backup method and versioning status are **unverified**, so this guide provides no backup command or version-deletion procedure. If data must be retained, stop and prepare and verify an appropriate backup plan before deletion.
4. Do not include personal CVs, credentials, cookies, real email addresses, account IDs, or sensitive ARNs in screenshots. Use fictional data only in illustrative captures.

**Evidence to add — `MISSING EVIDENCE`:** lab resource retention/backup configuration with identifying information redacted. No capture of the lab's current state is available.

## 4. Delete lab stacks by dependency

### Step 4 — Confirm the app stack is disposable

1. Only after inventory and data decisions, reopen **CloudFormation → Stacks → `jd-match-cv-workshop` → Resources**.
2. Read each resource's policy in the deployed template. If a table, CV bucket, log, or other resource is `Retain`, policy is unclear, a resource is shared, or data is unsettled: **stop; do not delete the stack**.
3. If the stack and all contents are disposable lab resources, choose **Delete** in CloudFormation and confirm the exact stack. Do not delete by a similar name or from a multi-stack selection.
4. Follow **Events** to a terminal state. `DELETE_COMPLETE` confirms stack deletion completed; review retained resources and `DELETE_FAILED` separately in step 6.

**Evidence to add — `MISSING EVIDENCE`:** the actual lab stack's pre-deletion confirmation screen (do not confirm deletion while capturing it). No cleanup-lab screenshot exists.

### Step 5 — Handle the artifact stack separately

The artifact stack manages its deployment-package bucket. These are separate stacks; process the app stack first so packages needed for rollback remain available until no longer needed. Template documentation records `DeletionPolicy: Retain` and `UpdateReplacePolicy: Retain` for the bucket, a 30-day object expiration lifecycle, and a one-day abort rule for incomplete multipart uploads. Deleting the artifact stack can therefore **leave the bucket and its ongoing cost**; lifecycle is not proof that the bucket is empty.

1. Proceed only after reviewing the app stack, confirming rollback is no longer needed, and identifying the bucket from `ArtifactBucketName`.
2. Verify bucket ownership and Region. Check **Versioning** and **Object Lock** in S3 before touching objects.
3. If versioning is enabled, Object Lock is configured, or either state is unclear: stop. Safe deletion procedures for these versions/retention settings are not verified here.
4. Do not empty a bucket containing packages that must be retained. If deletion is approved and Versioning/Object Lock are verified absent, operate manually only in the verified bucket; then verify contents before deciding what follows. This guide does not remove Retain or delete the bucket.

**Evidence to add — `MISSING EVIDENCE`:** actual lab artifact bucket identified by its Output, with versioning/object-retention status. No suitable screenshot exists; `delete-s3.png` belongs to the sample lab.

## 5. Verify after cleanup

### Step 6 — Review actual status

1. In CloudFormation, save final **Events** and **Resources** for each stack. Record `DELETE_COMPLETE`, `DELETE_FAILED`, and retained resources; do not present expected states as actual results.
2. Reconcile verified physical IDs with Lambda/Function URL, DynamoDB, S3, event source mappings, SQS, CloudWatch log groups/alarms, and IAM. Identify remaining resources as lab, shared, or unexplained.
3. For deletion failures, read the status reason and dependency; do not repeat deletion blindly. Keep retained/failed resources until the owner decides how to handle them.
4. CloudWatch logs and retained resources can remain; the lab's full retention settings are unverified. Billing/Cost Explorer data can lag, so check again after cost data refreshes.

**Observed lab cleanup verification (30/11/2026 — verified on isolated personal AWS Free Plan lab in `ap-southeast-2` using the exact same `infra/template.yaml` & `infra/artifacts.yaml`, leaving `ap-southeast-1` production untouched):**

- Emptied `CvBucket` (3 objects → 0 objects) and deleted the app stack `jd-match-cv-workshop` to `DELETE_COMPLETE` (Function URL returned `403`, DynamoDB table `jd-match-cv-workshop`, both Lambda functions `-api`/`-review`, SQS queue, and all 3 CloudWatch Alarms removed).
- Deleted the artifact stack `jd-match-cv-workshop-artifacts` to `DELETE_COMPLETE`, confirmed `ArtifactBucket` remained due to `DeletionPolicy: Retain`, then emptied the 2 deployment objects and deleted the bucket manually.

![CloudFormation showing both lab stacks at DELETE_COMPLETE](../../images/jd-match-cv/cleanup/01-cloudformation-deleted.png)

![Amazon S3 confirming 0 remaining buckets after emptying and deleting both CvBucket and ArtifactBucket](../../images/jd-match-cv/cleanup/02-s3-buckets-empty.png)

![AWS Lambda confirming jd-match-cv-workshop-api and jd-match-cv-workshop-review have been removed](../../images/jd-match-cv/cleanup/03-lambda-functions-clean.png)

## 6. Production — retirement note, not performed

Production is still needed for the demo/video. Do not apply the lab deletion steps above to `jd-match-cv-demo` or `jd-match-cv-demo-artifacts`. No production service, stack, bucket, data, log, queue, alarm, IAM resource, or configuration has been stopped or deleted.

Before a separate retirement plan, the project owner must approve the service shutdown time, user notice, data retention, resource scope, rollback plan, and accountable operator. Re-inventory the account/Region, template, Outputs, Tags, Events, and actual policies at that time. Resources with `Retain` can continue to incur charges; a budget is an alert, not a spending cap.

### References

- [Workshop AWS deployment guide](../5.4-AWS/)
- [Delete a CloudFormation stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-delete-stack.html)
- [DeletionPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html)
- [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
