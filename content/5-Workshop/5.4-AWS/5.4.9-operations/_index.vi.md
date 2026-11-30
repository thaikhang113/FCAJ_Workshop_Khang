---
title: "Giám sát và xử lý sự cố"
date: 2026-11-30T00:00:00+07:00
weight: 9
chapter: false
pre: " <b> 5.4.9. </b> "
---

### 1. Thu log và metrics đúng khoảng kiểm tra

Mở **Lambda → Functions → API/worker → Monitor → View CloudWatch logs**. Chọn khoảng thời gian của lần thử và đúng log stream. Ghi request ID, lỗi an toàn, Duration, Billed Duration, Memory Size, Max Memory Used; ghi Init Duration khi REPORT có trường này. Không suy tất cả request không có Init Duration đều warm.

Hai log group theo template là `/aws/lambda/<stack>-api` và `/aws/lambda/<stack>-review`, retention 7 ngày. Dùng log đã che dữ liệu để đối chiếu; không bật log toàn bộ CV, cookie hoặc body request chỉ để có minh chứng.

**Ảnh 5.4.9-A — log worker gắn với cửa sổ nộp CV giả.**

1. Mở log group `/aws/lambda/jd-match-cv-demo-review`; retention hiển thị **1 week**.
2. Chọn stream `2026/11/30/[$LATEST]c24c9eb5f28c43c3ad81ee53cca0e2c9`.
3. Đọc START **04:32:20.856Z**, END/REPORT **04:32:21.951Z**, RequestId `de1ee79c-5491-4f67-8bbd-0f2e616e7751`. Duration **1094.68 ms**, Billed **1583 ms**, Max Memory **122 MB**, Init **487.85 ms**.
4. Đối chiếu item ở 5.4.8: `reviewedAt=04:32:21.891Z`, `reviewState=completed`. Log thành công không chứa application ID; đây là tương quan thời gian và dữ liệu, không phải distributed trace. REPORT API cùng cửa sổ chưa thu trong bộ ảnh này.

![Retention và log stream / Retention and log stream](../../../../images/jd-match-cv/e2e-2026-11-30/30-worker-log-streams.jpg)

![Worker START END REPORT](../../../../images/jd-match-cv/e2e-2026-11-30/31-worker-invocation-log.jpg)

### 2. Kiểm tra ba alarm

Vào **CloudWatch → Alarms → All alarms**, lọc theo tên stack:

| Hậu tố tên alarm | Metric và ngưỡng template |
| --- | --- |
| `review-errors` | Lambda Errors Sum > 0 trong 300 giây, 1 kỳ |
| `review-backlog` | IteratorAge Maximum > 120.000 ms trong 3 kỳ, mỗi kỳ 60 giây |
| `review-dead-letters` | SQS ApproximateNumberOfMessagesVisible Maximum > 0 trong 60 giây |

`TreatMissingData=notBreaching` không chứng minh đã có traffic thành công. Worker dùng partial batch failures nên vẫn cần đọc backlog, queue và trạng thái đơn; không chỉ nhìn metric Errors. Ba alarm hiện không có AlarmActions, vì vậy trạng thái đổi không tự gửi email. Cảnh báo AWS Budget là cấu hình độc lập.

**Ảnh 5.4.9-B — alarm hiện tại và giới hạn thông báo.**

1. Lọc `jd-match-cv-demo` trong **CloudWatch → Alarms**.
2. Mở từng alarm `review-errors`, `review-backlog`, `review-dead-letters`; cả ba ở **OK** tại lần thu.
3. Kiểm tra **Details → Actions**: **No actions**. Vì chưa có notification action, không đánh dấu hoàn tất cảnh báo tự động. Cần cấu hình kênh nhận và kiểm tra thông báo riêng trước nghiệm thu vận hành.

![CloudWatch alarm và ngưỡng / Alarm and threshold](../../../../images/jd-match-cv/e2e-2026-11-30/38-cloudwatch-error-alarm.jpg)

![Ba alarm OK, No actions / Three OK alarms, no actions](../../../../images/jd-match-cv/e2e-2026-11-30/annotated/39-cloudwatch-three-alarms-annotated.jpg)

### 3. Xử lý lỗi theo lớp

| Biểu hiện | Kiểm tra trước | Hướng xử lý |
| --- | --- | --- |
| CLI hết hạn / AccessDenied khi deploy | Profile, account, region, phiên, quyền của danh tính deploy | Đăng nhập lại hoặc xin đúng quyền; không cấp wildcard toàn account |
| Stack rollback | Events của tài nguyên lỗi đầu tiên, xung đột tên, quota | Sửa nguyên nhân và review change set tiếp theo |
| API không đọc được dữ liệu sau tạo lab | Seed đúng bảng, AdminEmail và role API | Không seed đè dữ liệu dùng chung hoặc công khai mật khẩu |
| API lỗi transaction | Quyền item/ConditionCheckItem trên đúng bảng, điều kiện đồng thời | Đối chiếu policy và log; không bỏ kiểm tra cạnh tranh dữ liệu |
| CV ở pending | Async flag, mapping/filter, stream, worker logs, S3 GetObject | Sửa nguyên nhân, kiểm tra record còn hạn trước phục hồi |
| CV ở manual | PDF đọc được văn bản không; định dạng tài liệu | HR xem thủ công; không coi là lỗi hạ tầng mặc định |
| Failure queue có message | Loại lỗi, tuổi record và item nguồn | Giữ message phục vụ điều tra; không coi metadata là toàn bộ CV để replay |

### 4. Chi phí, rollback và kế hoạch dừng production

Mở **Billing and Cost Management → Budgets / Cost Explorer** để theo dõi sau khi dữ liệu cập nhật. Budget 5 USD của tài khoản hiện có là cảnh báo, không phải mức chặn phí; template này không tự tạo budget cho lab mới. Ghi rõ phạm vi account/region và độ trễ khi dùng số liệu chi phí.

Nếu cập nhật code làm canary thất bại, quay về gói/template đã lưu theo change set rollback được duyệt, giữ bảng và CV. Rollback code không khôi phục dữ liệu đã sửa. Artifact lifecycle 30 ngày có thể làm mất gói cũ nên cần kiểm tra trước khi hứa có thể quay lại.

Mục [Kế hoạch dọn production]({{< relref "5-Workshop/5.6-Cleanup" >}}) chỉ ghi trình tự dừng `jd-match-cv-demo`; **không phải lệnh thực hiện và không có tài nguyên nào được xóa trong workshop này**. Chỉ tiến hành sau khi chủ dự án duyệt thời điểm dừng dịch vụ, dữ liệu cần giữ và phạm vi xóa. Stack, bucket Retain, object, log và alarm còn tồn tại có thể tiếp tục phát sinh phí.

**Kết quả cần kiểm tra:** đủ log/metric gắn với lần thử, biết tín hiệu lỗi và giới hạn phục hồi, ghi rõ tài nguyên giữ lại. Số liệu chi phí và kết quả trước đây nằm tại [Kiểm thử, giám sát và chi phí]({{< relref "5-Workshop/5.5-Verification" >}}).

### Tài liệu tham khảo

- [Xem Lambda logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs-view.html)
- [CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [Xóa CloudFormation stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-delete-stack.html)
