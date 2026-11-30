---
title: "Create and execute a change set"
date: 2026-11-30T00:00:00+07:00
weight: 4
chapter: false
pre: " <b> 5.4.4. </b> "
---

### 1. Prepare a fresh lab

Ensure `.aws-build` and the approved artifact bucket exist. From the application root, upload artifacts and prepare a change set **without execution**:

```powershell
sam deploy --guided --template-file infra/template.yaml --stack-name jd-match-cv-workshop --profile jdmatch-deploy --region ap-southeast-1 --no-execute-changeset
```

Select the step 5.4.3 artifact bucket in the guided flow. Prompt wording varies by SAM version; these parameter names come from the template.

| Parameter | Lab value |
| --- | --- |
| Stack / Region | `jd-match-cv-workshop` / `ap-southeast-1` |
| TableName | `jd-match-cv-workshop`, not owned by another stack |
| CvBucketName | Empty for a generated name; an explicit name must be globally unique |
| AdminEmail | `hr.admin@jdmatch.example`, fictional web account |
| EnableAsyncReview | `true` |
| EnableMeasurement | `false` |
| FunctionMemorySize / FunctionArchitecture | `512` / `x86_64` |
| LogRetentionDays | `7` |
| ResetEmailKey / ResetEmailFrom | Empty; password-reset email is not enabled |

Keep default rollback. SAM requires IAM role creation capability (`CAPABILITY_IAM`); review the template permissions first. Do not save secrets in `samconfig` or terminal screenshots. AWS identities and HR application accounts are separate.

### 2. Review the change set

Open **CloudFormation → Stacks → jd-match-cv-workshop → Change sets → new change set → Changes**. Check API Lambda/URL/role/logs, DynamoDB, CV bucket/policy, and optional worker/mapping/queue/alarms against the template. SAM also generates supporting URL and permission resources.

Add is expected for a **new lab**. For an **existing stack**, review every Modify, Replacement, and Remove; stop on an unexpected table/bucket replacement or deletion. Do not apply fresh-lab parameters to `jd-match-cv-demo`. Existing deployments require preserved parameters, rollback artifacts, and a separate UPDATE change set.

**Image 5.4.4-A — historical change set, captured after execution.**

1. In `jd-match-cv-demo`, open **Change sets → Last executed change set**.
2. Open `main-2390f68-20261130`. Console reports `CREATE_COMPLETE` and `EXECUTE_COMPLETE`, created at **11:22:49**, executed at **11:24:10 UTC+07 on 30 November 2026**.
3. Scroll to **Resource changes**: `ApiFunction` and `ReviewWorker` are **Modify**, **Replacement=False**.
4. These are post-deployment historical records. No pre-Execute review image was captured. Do not recreate the old change set for a screenshot. A change-set name does not establish a code hash.

![Change set thực thi gần nhất / Last executed change set](../../../images/jd-match-cv/e2e-2026-11-30/17-last-executed-change-set.jpg)

![Thông tin change set / Change set overview](../../../images/jd-match-cv/e2e-2026-11-30/48-executed-change-set-details.jpg)

![Hai Lambda thay đổi / Two Lambda changes](../../../images/jd-match-cv/e2e-2026-11-30/49-change-set-two-lambdas.jpg)

### 3. Execute and observe

1. Execute the exact change set after it matches the approved scope.
2. Watch **Events** for `CREATE_COMPLETE` or `UPDATE_COMPLETE`.
3. On failure, record the relevant resource error and rollback state; do not execute again during an active operation.
4. Check actual physical resource IDs under **Resources**.
5. Record **Outputs**: `FunctionUrl`, `TableName`, `CvBucketName`, and, with async enabled, `ReviewWorkerName` and `ReviewFailureQueueUrl`.

**Image 5.4.4-B — status, Events, Resources and Outputs for the same stack.**

1. Open **Stack info**: `jd-match-cv-demo` is `UPDATE_COMPLETE`.
2. Open **Events**: the update completed at **11:24:25 UTC+07 on 30 November 2026**.
3. Use **Resources** for physical IDs and **Outputs** for the table, bucket, function names and URL.
4. Correlate the website in 5.4.6 and application in 5.4.8. Stack completion alone does not prove business correctness.

![Stack UPDATE_COMPLETE](../../../images/jd-match-cv/e2e-2026-11-30/annotated/13-stack-overview-annotated.jpg)

![Events hoàn tất / Completed Events](../../../images/jd-match-cv/e2e-2026-11-30/16-stack-events.jpg)

![Resources của stack / Stack Resources](../../../images/jd-match-cv/e2e-2026-11-30/15-stack-resources.jpg)

![Outputs của stack / Stack Outputs](../../../images/jd-match-cv/e2e-2026-11-30/14-stack-outputs.jpg)

**Acceptance:** completed stack, required outputs, and no out-of-scope changes. Stack completion alone does not establish application or E2E correctness.

### References

- [SAM deploy options](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-deploy.html)
- [CloudFormation change sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html)
- [IAM capabilities](https://docs.aws.amazon.com/AWSCloudFormation/latest/APIReference/API_CreateChangeSet.html)
