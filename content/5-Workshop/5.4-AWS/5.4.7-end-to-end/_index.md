---
title: "Test your new deployment"
date: 2026-11-30T00:00:00+07:00
weight: 7
chapter: false
aliases: ["/5-workshop/5.4-aws/5.4.8-end-to-end/"]
pre: " <b> 5.4.7. </b> "
---

Open **your lab's FunctionUrl** and have **cv-mau.pdf** ready. Screenshots show the team's site; some buttons or placements may differ slightly from the workshop revision.

### 1. Upload a CV and apply as a candidate

Open **Việc làm** (Jobs) and find **Frontend Developer Intern — Mạch số Studio**. When signed out, choose **Đăng nhập để ứng tuyển** (Sign in to apply).

![Location of the sign-in-to-apply button](../../../images/jd-match-cv/workshop/annotated/5-4-8-p01-job-listing.png)

In the form, enter the **candidate** email and password from [5.4.5]({{< relref "5-Workshop/5.4-AWS/5.4.5-application" >}}) (1), then choose **Đăng nhập** (Sign in) (2).

![Enter credentials, then select Sign in](../../../images/jd-match-cv/workshop/annotated/5-4-8-sign-in-flow.png)

If you need another account, choose **Đăng ký** (Register) at the bottom of the form. Enter a name, email and password (1), then choose **Tạo tài khoản** (Create account) (2).

![Fill out the form, then create a candidate account](../../../images/jd-match-cv/workshop/annotated/5-4-8-register-flow.png)

Click your avatar in the top bar to open **Hồ sơ cá nhân** (Personal profile).

![Avatar in the top bar that opens the personal profile](../../../images/jd-match-cv/workshop/annotated/5-4-7-open-candidate-profile.png)

In **Thư viện CV** (CV library), choose **Thêm CV PDF hoặc DOCX** (Add PDF or DOCX CV) and select **cv-mau.pdf**. When the file appears in the list, **Xem CV** (View CV), if present, opens a PDF in the browser viewer.

![The CV library within the personal profile](../../../images/jd-match-cv/workshop/annotated/5-4-8-p03-cv-library-context.png)

Go back to the listing. Scroll to **Ứng tuyển vị trí này** (Apply for this position), select the CV and click **Nộp CV** (Submit CV).

![Select a CV and submit](../../../images/jd-match-cv/workshop/annotated/5-4-8-p07-select-cv-context.png)

Check **Hồ sơ đã nộp** (Application submitted), then open **Đơn đã nộp** (Submitted applications) and find the same job. Record the submission time if you need to match records later.

![Application submission result](../../../images/jd-match-cv/workshop/annotated/5-4-8-p08-application-submitted-context.png)

### 2. Open the same application as a recruiter and update it

Open a private browser window, use the same **FunctionUrl**, and sign in using **recruiter** from [5.4.5]({{< relref "5-Workshop/5.4-AWS/5.4.5-application" >}}). Select **Quản lý tuyển dụng** (Recruiting management) in the top bar. Select the listing on the left and open the new applicant in **Bảng xếp hạng** (Ranking). To try a company-specific recruiter, open **Quản lý HR** (Manage recruiters), enter a test email, select **Mời HR** (Invite recruiter), and open the invitation link in a separate session.

![Recruiting toolbar, listing sidebar and ranking](../../../images/jd-match-cv/workshop/annotated/5-4-8-p10-hr-company-queue-context.png)

**Tiêu chí JD** (JD criteria) is in the recruiting toolbar. If the application shows **Đang phân tích CV** (Analysing CV), wait briefly and choose **Tải lại hồ sơ** (Reload applications). Look for a review result or a manual review message. You can use **Tải CV gốc** (Download original CV) in the details column to check the file.

![Location of the JD criteria button](../../../images/jd-match-cv/workshop/annotated/5-4-8-p11-hr-rubric-context.png)

In **Chi tiết hồ sơ** (Application details), scroll past the original CV download to **Trạng thái tuyển dụng** (Recruitment status) and choose **Đang xem xét** (Under review).

![Location of the status control within the recruiter workspace](../../../images/jd-match-cv/workshop/annotated/5-4-8-p12-hr-status-context.png)

Scroll past the notes to **Lịch sử trạng thái** (Status history) and find the entry for the new milestone.

![Location of the status history on a separate sample application](../../../images/jd-match-cv/workshop/annotated/5-4-8-p12-hr-status-history-example.png)

### 3. Verify the candidate sees the update

Return to the candidate's window and reload **Đơn đã nộp** (Submitted applications). Confirm the same job now shows **Đang xem xét** (Under review). This confirms both roles acted on the same lab data. If review remains pending, see [5.4.8 — Troubleshoot]({{< relref "5-Workshop/5.4-AWS/5.4.8-operations" >}}).

![Under review in the candidate notification and status timeline](../../../images/jd-match-cv/workshop/annotated/5-4-8-candidate-status-result.png)
