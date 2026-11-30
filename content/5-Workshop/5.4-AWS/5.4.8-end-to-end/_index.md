---
title: "Run end-to-end checks"
date: 2026-11-30T00:00:00+07:00
weight: 8
chapter: false
pre: " <b> 5.4.8. </b> "
---

Sections 1–6 preserve **run 1**. **Section 7** adds run 2 with candidate-side status and notification verification. Original CV download remains unresolved.

### 1. Prepare a traceable scenario

The **30 November 2026** evidence run used the existing production application, one fictional candidate and a text-readable PDF, after approval. The successful submission attempt started at **11:32:20 Vietnam time / 04:32:20 UTC**; the submitted-application image was captured at **11:33:36 / 04:33:36 UTC**. DynamoDB timestamps have now been correlated in step 3. Storage, review completion and the HR transition are evidenced. HR CV download hit an authentication error, and the run 1 candidate has not signed back in to verify the new status (run 2 is verified in section 7). Full E2E acceptance remains incomplete.

| Component | Value used in this run |
| --- | --- |
| Website | [JD Match CV production](https://rzknkxhn4fzh7jyinbmeckhtba0mwxmp.lambda-url.ap-southeast-1.on.aws/) |
| Candidate | Workshop Candidate E2E, fictional data |
| Job | Frontend Developer Intern / Mạch số Studio |
| Job ID | `demo-machso-frontend-intern` |
| Public deadline | 28 January 2027 |
| File | [workshop-candidate-e2e.pdf](../../../images/jd-match-cv/e2e-2026-11-30/workshop-candidate-e2e.pdf), 2,925 bytes, one page |
| Scope | One fictional account, one application confirmed in the UI; no load test |

For reproduction, use your own fictional account and keep access details private. Do not reuse AWS passwords. Use one role at a time; tabs in the same browser share the application session.

HR selects or creates a Published job with a valid deadline and rubric, such as “Frontend Developer — Workshop.” Use “Workshop Candidate,” `.example` contact information, and no personal data. Example text to export as PDF:

```text
Workshop Candidate — synthetic CV for testing only.
Built a React and TypeScript application for managing sample job listings.
Implemented form validation and worked with a Node.js API.
Designed sample data and deployed a learning application using AWS Lambda.
This document contains fictional experience and must not be used for recruitment.
```

Choose terms from the HR-managed JD so the result can be checked. Do not preassign a score without reviewing the rubric. Follow the actual form's format and size limits.

**Image 5.4.8-A — job and rubric before submission, captured on 30 November 2026.**

1. Open the website, select **Việc làm**, then **Frontend Developer Intern**.
2. Verify **Mạch số Studio**, the deadline **28/01/2027**, and public requirements. Guests see **Đăng nhập để ứng tuyển** at the bottom.

![Public job details and sign-in requirement](../../../images/jd-match-cv/e2e-2026-11-30/03-job-detail-guest.jpg)

3. Authorized HR opens **Quản lý tuyển dụng**, selects **Frontend Developer Intern** in the job list, then clicks **Tiêu chí JD**. The recorded version 1 contains JavaScript 30, CSS 25, React 20, Git 15 and personal projects 10. This is an HR screen, not a candidate response.

![HR verifies the selected job rubric before submission](../../../images/jd-match-cv/e2e-2026-11-30/10-hr-job-rubric.jpg)

4. Click **Đóng tiêu chí**. HR observed **0 applications** for this job before the successful submission. Do not alter the rubric to force a sample score.

![The selected job had zero applications before submission](../../../images/jd-match-cv/e2e-2026-11-30/09-hr-job-empty.jpg)

### 2. Submit as the candidate

1. At the bottom of the JD, click **Đăng nhập để ứng tuyển**. The sign-in page retains the selected Job ID.

![Sign-in page retains the intended job](../../../images/jd-match-cv/e2e-2026-11-30/04-login-required.jpg)

2. For a new candidate, click **Đăng ký**. Enter a fictional name, `.example` email and a unique password of at least eight characters, then click **Tạo tài khoản**. Never publish the password.

![Candidate registration form before entering account details](../../../images/jd-match-cv/e2e-2026-11-30/05-register-empty.jpg)

3. After sign-in, verify **Workshop Candidate E2E / Ứng viên** in the header. Reopen the intended JD, scroll to **Ứng tuyển vị trí này**, and click **Chọn CV PDF hoặc DOCX**.
4. Select the sample PDF and verify `workshop-candidate-e2e.pdf`. The form accepts PDF/DOCX up to 3 MB; this run uses PDF for the review-worker path.

**Image 5.4.8-B — file selection and submitted application, captured on 30 November 2026.**

![Fictional candidate selects the correct PDF before submission](../../../images/jd-match-cv/e2e-2026-11-30/11-candidate-cv-ready.jpg)

5. Click **Nộp CV** once and wait. Do not retry while the previous write outcome is unknown. When using DevTools Network, record status/time without cookies, tokens or request bodies. This evidence run records the UI result, not the submission HTTP status.
6. **Đơn đã nộp** shows the correct job, company, filename and initial **Đã nộp** status. This image confirms the candidate step ran on production.

![Candidate sees one submitted sample PDF application](../../../images/jd-match-cv/e2e-2026-11-30/12-candidate-application-submitted.jpg)

### 3. Correlate storage and worker processing

**Image 5.4.8-C — the same application in DynamoDB, S3 and worker evidence, captured 30 November 2026.**

1. Open **DynamoDB → PartiQL editor**. Query only the synthetic application key, without scanning the table:

```sql
SELECT "key", "value" FROM "jd-match-cv-demo"
WHERE "key" = 'application:7b1e26306ffeac86417dc03f24bbbb02b0e1467faf2d5068762318490cec0fb0'
```

2. Click **Run → JSON view**. `value` holds serialized JSON. Compare the fields below; do not inspect users, sessions or other applications:

| Field | Observed value |
| --- | --- |
| Application ID | `7b1e26306ffeac86417dc03f24bbbb02b0e1467faf2d5068762318490cec0fb0` |
| Job ID | `demo-machso-frontend-intern` |
| Fictional candidate ID | `3cff3a77-7f2d-4dd9-85f2-ba4a4125938f` |
| File key | `a8bd87d0-acf5-49a7-beb7-5fc42353248d.pdf` |
| submittedAt | `2026-11-30T04:32:19.595Z` |
| reviewedAt / reviewState | `2026-11-30T04:32:21.891Z` / `completed` |
| criteriaVersion | `1`, five criteria in the snapshot |

![JSON view of the synthetic application](../../../images/jd-match-cv/e2e-2026-11-30/43-synthetic-application-json.jpg)

3. Open **S3 → CV bucket → Objects**. Filter the exact key `cv/a8bd87d0-acf5-49a7-beb7-5fc42353248d.pdf` and open the object.

![S3 filtered to the synthetic CV object](../../../images/jd-match-cv/e2e-2026-11-30/22-s3-filtered-object.jpg)

4. Under **Properties**, compare last modified **11:32:20 UTC+07** and Console size **2.9 KB** with the **2,925-byte** sample. The Singapore object uses **SSE-S3**. ETag `30f3fd7a63279d33cf9ceffaca83daa7` matches the sample MD5, and CRC32 `zzO+/w==` also matches. A downloaded byte-for-byte comparison was not completed; the result covers metadata/checksums.

![Synthetic object key, time and size, with owner redacted](../../../images/jd-match-cv/e2e-2026-11-30/23-s3-object-overview.jpg)

![Actual object SSE-S3 and CRC32](../../../images/jd-match-cv/e2e-2026-11-30/24-s3-object-encryption.jpg)

5. Open **CloudWatch → Logs → /aws/lambda/jd-match-cv-demo-review**, then the stream with **04:32:20–04:32:21 UTC** events. START `04:32:20.856Z`, END/REPORT `04:32:21.951Z`; the item's `reviewedAt` falls within this window. Duration **1094.68 ms**, Billed **1583 ms**, Max Memory **122 MB**, Init **487.85 ms**. Success logs contain no application ID; this is not a distributed trace. Item timestamps differ by **2,296 ms (2.296 seconds)** for this one observation, not a load benchmark.

![Worker invocation in the synthetic application window](../../../images/jd-match-cv/e2e-2026-11-30/31-worker-invocation-log.jpg)

`completed` means processing ended. HR observed **0/100**: JavaScript/CSS/React/Git had quotes requiring **Cần HR xác nhận**, while personal projects had **Chưa tìm thấy bằng chứng**. Processing completion is not a hiring outcome. The score was not changed for evidence.

### 4. Verify HR and authorization

**Image 5.4.8-D — HR review and status transition; CV download still fails.**

1. Sign in as authorized HR. Open **Quản lý tuyển dụng → Frontend Developer Intern**, **Mạch số Studio**. Select **Workshop Candidate E2E**. Verify one application and `workshop-candidate-e2e.pdf`.
2. Expand **JavaScript** and inspect the **Trang 1** quote. The observed score is **0/100**, with evidence requiring HR confirmation.

![HR sees the correct synthetic candidate and review](../../../images/jd-match-cv/e2e-2026-11-30/44-hr-synthetic-review.jpg)

3. Under **Trạng thái tuyển dụng**, select **Đang xem xét**. Reload the list and select the same job again. The status persists; previous states are disabled.
4. History records the HR transition at **13:31 on 30 November 2026**. Query the same DynamoDB key: `status="Đang xem xét"`, `previousStatus="Đã nộp"`, `newStatus="Đang xem xét"`, `changedAt="2026-11-30T06:31:08.464Z"`. No real application was changed.

![HR transition and persisted history after reloading](../../../images/jd-match-cv/e2e-2026-11-30/45-hr-under-review.jpg)

5. Click **Tải CV gốc**. This run navigated to `/api/admin/applications/<applicationId>/cv` and returned `{"error":"Vui lòng đăng nhập để tiếp tục."}`. The HTTP status was not captured. Download did not complete and is not PASS. Returning to the app showed sign-in was required. The cause remains undiagnosed; inspect the download/session flow before changing it.

![Authentication error from the synthetic CV download link](../../../images/jd-match-cv/e2e-2026-11-30/46-hr-download-auth-error.jpg)

6. Sign back in as **the same Workshop Candidate E2E**, open **Đơn đã nộp**, and verify **Đang xem xét**. This step remains incomplete for run 1; run 2 is independently verified in section 7. HR's “Ứng viên thấy trạng thái” label does not substitute for a candidate-side observation.
7. Cross-company HR and second-candidate authorization checks require approved fictional accounts and records. They were not run here; private S3 and guest rejection do not prove them.

### 5. Record actual results

| Check | Result / time | Evidence |
| --- | --- | --- |
| Guest browses JD and must log in to apply | PASS in UI, 30 November 2026 | 5.4.8-A/B |
| Candidate submits PDF and sees application | PASS in UI; attempt 11:32:20, capture 11:33:36 Vietnam time | 5.4.8-B |
| Application matches S3 object | PASS metadata/checksums; downloaded byte comparison incomplete | 5.4.8-C |
| Worker review update | PASS completed state; item/log correlation by time, without distributed trace ID | 5.4.8-C |
| HR reads review and advances status | PASS; UI/DynamoDB persisted Đang xem xét at 13:31:08 | 5.4.8-D |
| HR downloads original CV | FAIL: sign-in required; download incomplete | 5.4.8-D |
| Candidate sees update; unauthorized access rejected | Full case not accepted yet | 5.4.8-D |

The observed steps ran on the existing production deployment. Run 1 is not PASS because CV download failed and candidate-side status was not confirmed; run 2 adds candidate confirmation in section 7, while download remains unresolved. W62 `5f3bf15` is historical evidence. Console now shows `main-2390f68-20261130` changing two Lambdas; its name is not used to prove the running package code hash. Stop new submissions on HTTP 5xx, AccessDenied, file mismatch or no status update, and inspect logs.

### 6. Handle a session-role change between tabs

An earlier submission was rejected with **“Trang này dành cho ứng viên.”** Reloading revealed a **Nhà tuyển dụng** session. Before the successful attempt, HR verified **0 applications** for the selected job. After signing out of HR and back into the fictional candidate, exactly one application appeared. This observation shows why the role must be checked after account switches; it does not establish why the session changed.

1. On this message, stop submitting and reload to inspect the current role.
2. Sign out and sign into the intended candidate; inspect submitted applications before retrying.
3. When switching to HR acceptance, avoid simultaneous role changes in tabs sharing the session. Retain the error image for troubleshooting instead of fabricating success.

### 7. Additional run: verify both roles on the same fictional application

Run 2 received separate approval for **one additional fictional candidate**, **one synthetic PDF submission** to the existing demo job and an incremental budget cap of **USD 0.10**. This is an approved limit, not measured spend. This run uses **Workshop Candidate E2E 2**; do not combine its IDs/times with run 1 in sections 1–6.

| Correlation field | Run 2, 30 November 2026 |
| --- | --- |
| Application ID | `7b69c028785591b1fc2b9fe4d6a906b17b94f46fe8f75816ce9ee89918cfb04d` |
| Job / fictional candidate ID | `demo-machso-frontend-intern` / `c3f248fd-35b4-46fb-b2dd-83a509277144` |
| S3 file key | `cv/d80b5f02-31e2-4a14-a1f1-d1de17f6df35.pdf` |
| submittedAt / reviewedAt | `2026-11-30T07:19:35.370Z` / `2026-11-30T07:19:37.464Z` |
| HR transition | `2026-11-30T07:30:28.527Z` = **14:30:28 Vietnam time** |
| Candidate observation | **Đang xem xét**, **1 unread status notification** |

1. Sign into the second fictional candidate. Verify **Workshop Candidate E2E 2 / Ứng viên** in the header, then open **Frontend Developer Intern / Mạch số Studio**. Do not resubmit using run 1.

![Second fictional candidate signed in](../../../images/jd-match-cv/e2e-2026-11-30/56-run2-candidate-signed-in.jpg)

2. Under **Ứng tuyển vị trí này**, choose `workshop-candidate-e2e.pdf` (2,925 bytes), verify the filename, and click **Nộp CV** once.

![Synthetic PDF ready for run 2](../../../images/jd-match-cv/e2e-2026-11-30/57-run2-pdf-ready.jpg)

3. Open **Đơn đã nộp**. Verify exactly one application for this new account, the correct job/file and **Đã nộp**. The two applications subsequently visible to HR belong to two different fictional accounts.

![Run 2 has one submitted application](../../../images/jd-match-cv/e2e-2026-11-30/annotated/58-run2-application-submitted-annotated.jpg)

4. Open **DynamoDB → PartiQL editor**, filter the `scope` index by job and fictional name using the query below, confirm the result matches the application ID above, and choose **Run → JSON view**. Read the JSON string in `value`: `reviewState=completed`, `criteriaVersion=1`, five snapshot criteria and the timestamps above. The initial screenshot is horizontally clipped; correlate with the manifest and the Console text that was read rather than inferring off-screen fields.

```sql
SELECT "key", "value" FROM "jd-match-cv-demo"."scope"
WHERE "scope" = 'job:demo-machso-frontend-intern'
AND contains("value", 'Workshop Candidate E2E 2')
```

![Initial clipped Console capture; correlate with manifest](../../../images/jd-match-cv/e2e-2026-11-30/59-run2-dynamodb-review.jpg)

5. Sign out of the candidate and into authorized HR. Select **Quản lý tuyển dụng → Frontend Developer Intern → Workshop Candidate E2E 2**. Expand **JavaScript**: a **Trang 1** quote is present with **Cần HR xác nhận** and **0/100** total. No evidence confirmation or score change was made during capture.

![HR reviews Workshop Candidate E2E 2](../../../images/jd-match-cv/e2e-2026-11-30/60-run2-hr-review.jpg)

6. Under **Trạng thái tuyển dụng**, select **Đang xem xét**. Wait for persistence, reload, and select the same job and candidate again. History retains **Đã nộp 14:19** and **Đang xem xét 14:30** before changing roles.

![Run 2 status and history persist after reload](../../../images/jd-match-cv/e2e-2026-11-30/annotated/61-run2-hr-status-persisted-annotated.jpg)

7. Rerun step 4's query. Compare `status="Đang xem xét"`, the transition from `Đã nộp` to `Đang xem xét`, role `recruiter`, `changedAt=2026-11-30T07:30:28.527Z`, and request ID `08f844fe-e22f-4e3a-9c2b-97c6a83106b4`. The long JSON string occupies one line; the image does not display its full contents.

![Run 2 DynamoDB item after HR transition](../../../images/jd-match-cv/e2e-2026-11-30/63-run2-dynamodb-status-history.jpg)

8. Sign out of HR and sign back into **the same second candidate**. Open **Đơn đã nộp**. Observe **Đang xem xét** in the progress tracker and **1 unread** status notification for this job at **14:30 30/11/26**. This verifies the candidate account, beyond HR's display label. In-app notification does not prove email/SNS delivery or CloudWatch incident notification.

![Second candidate sees updated status and one notification](../../../images/jd-match-cv/e2e-2026-11-30/annotated/62-run2-candidate-status-notification-annotated.jpg)

9. In **S3 → CV bucket → Objects**, open run 2's exact key. **Properties** shows Last modified **14:19:36 UTC+07**, **2.9 KB**, **SSE-S3**, `application/pdf`, ETag `30f3fd7a63279d33cf9ceffaca83daa7`, and CRC32 `zzO+/w==`. Both runs use the same PDF, so checksums match; keys and times differ. No byte comparison from an HR download is available.

![Run 2 S3 object, encryption and checksum](../../../images/jd-match-cv/e2e-2026-11-30/64-run2-s3-object.jpg)

10. Open **Lambda → jd-match-cv-demo-review → Monitor → View CloudWatch logs**. Select stream `2026/11/30/[$LATEST]6b563f9c56d14a7784a6a0de9cb126ff`. Compare START **07:19:36.375Z**, END/REPORT **07:19:37.605Z**, request ID `d970ef20-5004-4645-9088-79df38bac3c1`. Duration **1229.61 ms**, Billed **1698 ms**, Max Memory **118 MB**, Init **468.27 ms**. `reviewedAt` falls within this invocation. Successful logs omit application ID: this is time/item correlation, not a distributed trace. The **2094 ms** submittedAt/reviewedAt difference is one observation, not a benchmark.

![START END REPORT within the second run window](../../../images/jd-match-cv/e2e-2026-11-30/65-run2-worker-log.jpg)

| Run 2 scope | Result |
| --- | --- |
| PDF submission, visible application, completed review | PASS based on UI and Console item |
| Correct S3 key, metadata/checksums | PASS for metadata/checksum scope |
| HR reads review, advances status, reload persists | PASS |
| Candidate signs back in and sees update/notification | PASS |
| Original CV download by HR | Not retried in run 2; run 1 authentication failure remains unresolved |
| Cross-company/account authorization, load, recovery | Not run |

**PDF submission → review → HR update → candidate status/notification now has actual evidence. Overall acceptance remains PARTIAL because original CV download still fails.** The [run 2 manifest](../../../images/jd-match-cv/e2e-2026-11-30/run2-evidence-manifest.json) records IDs, timestamps and each image's SHA-256. Black rectangles redact AWS identifiers only. No passwords are stored in the report.

### 8. Verified and missing E2E scenarios

| Scenario | Observed result |
| --- | --- |
| 01 — Candidate authentication | Fictional candidate registered/signed in; production UI confirmed role. Credentials are not published. |
| 02 — Candidate profile and CV library | **Not tested:** profile editing and separate CV-library upload. Current evidence covers CV upload from the application form. |
| 03 — Job search and application | Public JD, job selection, PDF submission and application status checked. Advanced filters were not checked in this E2E run. |
| 04 — HR job management | HR selected a Published job and inspected rubric/application; job creation and Company Profile editing were not exercised. |
| 05 — HR CV download | **FAIL** in run 1: endpoint required sign-in and did not download the file. Not retried in run 2. |
| 06 — Matching and review worker | PDF reached `completed`; HR saw extracted evidence/rubric. Hiring accuracy was not measured; logs were correlated by time without a distributed trace ID. |
| 07 — Communication and notification | Candidate 2 saw updated status and in-app notification; email/SNS delivery was not checked. |
| 08 — Cross-role / authorization | Same synthetic application was observed in candidate, HR, DynamoDB, S3 and worker views. Unauthorized access, cross-company HR and another candidate were not tested. |

**Conclusion:** evidence supports reproduction of the observed flow, not acceptance of every feature. To move from PARTIAL to PASS, fix and verify HR download, then run authorization checks with approved fictional accounts; neither was performed during this documentation update.

### References

- [Application API and authorization](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/backend/api.mjs)
- [PDF review worker](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/backend/review-worker.mjs)
- [Viewing Lambda CloudWatch logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs-view.html)
