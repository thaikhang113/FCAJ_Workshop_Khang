---
title: "Tạo luồng xử lý CV bất đồng bộ"
date: 2026-11-30T00:00:00+07:00
weight: 6
chapter: false
aliases: ["/vi/5-workshop/5.4-aws/5.4.7-worker/"]
pre: " <b> 5.4.6. </b> "
---

### 1. Bật luồng ngay khi tạo stack

Ở [5.4.3]({{< relref "5-Workshop/5.4-AWS/5.4.3-deploy" >}}), tham số **EnableAsyncReview=true** yêu cầu CloudFormation tạo sẵn toàn bộ kết nối. Nếu quên bật và hai output **ReviewWorkerName**, **ReviewFailureQueueUrl** không xuất hiện, mở **CloudFormation → stack lab → Update stack**. Chọn cập nhật trực tiếp và **Use existing template**, đổi **EnableAsyncReview** thành **true**, kiểm tra phần thay đổi, bấm **Submit** và chờ **UPDATE_COMPLETE** trước khi nộp PDF.

| Bước | Thành phần được nối tự động |
| --- | --- |
| 1 | Ứng viên nộp PDF. API tạo bản ghi đơn với trạng thái xử lý **pending** nếu cần review bất đồng bộ. |
| 2 | DynamoDB Streams chuyển sự kiện **INSERT** có khóa bắt đầu **application:** tới Lambda **tên stack + -review**. |
| 3 | Worker đọc PDF trong S3, chấm theo rubric và cập nhật đơn thành **completed** hoặc **manual**. |
| 4 | Bản ghi hết lượt thử lại chuyển qua SQS. Dùng CloudWatch khi cần tìm lỗi. |

### 2. Xác nhận đã nối đúng nơi

Mở **CloudFormation → stack ứng dụng → Outputs → ReviewWorkerName**. Dùng tên này để mở **Lambda → Functions → worker → Configuration → Triggers**. Trigger **DynamoDB** cần ở trạng thái **Enabled**.

![Tab Configuration, mục Triggers bên trái và trạng thái Enabled của trigger DynamoDB](../../../../images/jd-match-cv/workshop/annotated/5-4-6-lambda-trigger-enabled.png)

Tiếp theo: [5.4.7 — Nộp PDF và thử luồng HR]({{< relref "5-Workshop/5.4-AWS/5.4.7-end-to-end" >}}).
