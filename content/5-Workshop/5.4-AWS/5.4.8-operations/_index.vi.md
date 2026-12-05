---
title: "Xử lý sự cố khi dựng lab"
date: 2026-11-30T00:00:00+07:00
weight: 8
chapter: false
aliases: ["/vi/5-workshop/5.4-aws/5.4.9-operations/"]
pre: " <b> 5.4.8. </b> "
---

### 1. Tìm nơi bắt đầu theo lỗi

| Bạn thấy gì? | Mở ở đâu và làm gì? |
| --- | --- |
| Console hoặc CloudShell báo hết phiên | Đăng nhập lại AWS Console, kiểm tra tài khoản, chọn lại **Asia Pacific (Singapore)** rồi mở CloudShell. |
| Stack tạo không thành công | **CloudFormation → stack lab → Events**. Xem lỗi tài nguyên đầu tiên. Sửa lỗi quyền, tên đã trùng hoặc quota trước khi thử lại. Nếu lần tạo đầu đã vào **ROLLBACK_COMPLETE**, xóa stack lab thất bại hoặc dùng tên lab mới rồi tạo lại. |
| Trang mở nhưng không có tin hoặc API trả lỗi | Kiểm tra **seeded: true**, **TableName** và **CvBucketName** lấy từ stack của bạn; dùng email HR trùng tham số **AdminEmail**. |
| PDF vẫn chờ xử lý | **Lambda → worker → Configuration → Triggers**; kiểm tra DynamoDB **Enabled**. Mở **SQS → Queues**, chọn queue theo **ReviewFailureQueueUrl** để xem có bản ghi lỗi hay không. |

### 2. Xem log của lần thử

Trong **CloudWatch → Logs → Log groups**, tìm **/aws/lambda/** kèm tên hàm: **tên stack + -api** cho lỗi web/API, hoặc **tên stack + -review** cho xử lý PDF. Chọn log stream gần thời điểm thử và xem **Log events**. Dòng **START/END** xác nhận có lần gọi; tìm lỗi tương ứng và đối chiếu kết quả đơn để xác nhận xử lý.

![Vị trí xem thời gian và nội dung sự kiện](../../../../images/jd-match-cv/workshop/annotated/5-4-9-log-events.png)

### 3. Xác nhận đúng bản ghi nếu cần phân biệt lỗi

Mở **DynamoDB → Explore items**, chọn bảng **TableName**, chọn **Scan** rồi thêm bộ lọc thuộc tính **key** kiểu **String**, điều kiện **Begins with**, giá trị **application:**. Chọn **Run**. Mở bản ghi khớp tin và giờ nộp đã ghi ở [5.4.7]({{< relref "5-Workshop/5.4-AWS/5.4.7-end-to-end" >}}). Trong chuỗi JSON của thuộc tính **value**, đối chiếu **jobId**, **submittedAt**, **reviewState** và **reviewedAt**. Dùng **Cancel** để thoát khi xem xong.

Khi kết quả đã rõ, ghi lại ở [5.5 — Nghiệm thu]({{< relref "5-Workshop/5.5-Verification" >}}) rồi [dọn lab]({{< relref "5-Workshop/5.6-Cleanup" >}}).
