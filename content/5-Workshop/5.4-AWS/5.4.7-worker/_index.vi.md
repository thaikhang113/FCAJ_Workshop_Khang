---
title: "Kiểm tra worker bất đồng bộ"
date: 2026-11-30T00:00:00+07:00
weight: 7
chapter: false
pre: " <b> 5.4.7. </b> "
---

### 1. Theo dõi đúng luồng xử lý

Khi `EnableAsyncReview=true`, API lưu CV PDF vào S3 và tạo item đơn ứng tuyển có `reviewState=pending`, snapshot JD và bộ tiêu chí. DynamoDB Streams phát sự kiện INSERT. Event source mapping lọc khóa `application:` và gọi worker. Worker đọc item và CV, đối chiếu theo snapshot, rồi cập nhật `reviewState` thành `completed` hoặc `manual` cùng `reviewedAt`.

Trạng thái review và mốc tuyển dụng là hai trường độc lập. Kết quả đối chiếu không tự tuyển hoặc loại ứng viên. Worker hiện xử lý PDF; DOCX đi theo hướng HR xem thủ công. Đây là đối chiếu từ khóa/rubric, chưa phải NLP hay OCR.

### 2. Kiểm tra Lambda và trigger

Mở **CloudFormation → Resources → ReviewWorker**, sau đó **Lambda → Configuration → Triggers**. Theo đường dẫn của DynamoDB trigger để kiểm tra event source mapping:

| Thuộc tính | Giá trị trong template |
| --- | --- |
| Handler / Runtime | `backend/review-worker.handler` / Node.js 22 |
| Memory / Timeout / Architecture | 512 MB / 60 giây / x86_64 |
| Mapping state | Enabled |
| Source | Stream của đúng JobTable, `KEYS_ONLY` |
| Starting position | `TRIM_HORIZON` |
| Batch size / Parallelization factor | 1 / 1 |
| Filter | `eventName=INSERT`, khóa `application:` |
| Retry attempts / Maximum record age | 3 / 3.600 giây |
| Response types | `ReportBatchItemFailures` |
| On-failure destination | ReviewFailureQueue |

**Ảnh 5.4.7-A — worker, trigger và retry thực tế.**

1. Mở `jd-match-cv-demo-review` → **Code**: Node.js **22.x**, handler `backend/review-worker.handler`, **x86_64**.
2. Chọn **Configuration → General configuration**: **512 MB / 60 giây**.
3. Chọn **Triggers**, mở **Details** của DynamoDB. State **Enabled**, Last processing result **OK**; đối chiếu filter INSERT/application, batch 1, retry 3, max age 3600, partial failures và failure destination với bảng trên.

![Worker runtime](../../../../images/jd-match-cv/e2e-2026-11-30/26-worker-runtime.jpg)

![Worker memory và timeout / Worker memory and timeout](../../../../images/jd-match-cv/e2e-2026-11-30/27-worker-general-configuration.jpg)

![DynamoDB trigger Enabled](../../../../images/jd-match-cv/e2e-2026-11-30/28-worker-trigger.jpg)

![Retry và SQS failure destination / Retry and failure destination](../../../../images/jd-match-cv/e2e-2026-11-30/29-worker-retry-destination.jpg)

### 3. Kiểm tra failure queue

Mở queue từ output `ReviewFailureQueueUrl` tại **SQS → Queues → queue của stack → Configuration / Monitoring**. Kiểm tra retention 14 ngày, SQS-managed encryption và policy TLS-only.

Queue này nhận thông tin sự kiện thất bại từ mapping sau chính sách retry/tuổi record; nó **không phải hàng đợi đầu vào xử lý CV**. Message có thể chỉ chứa metadata tham chiếu stream, không bảo đảm chứa CV hoặc toàn bộ record để replay. Không purge hoặc tự gửi lại message vào Lambda.

**Ảnh 5.4.7-B — failure queue hiện có.**

1. Mở **SQS → Queues**, chọn queue `jd-match-cv-demo-ReviewFailureQueue-…` của stack.
2. Danh sách tại thời điểm thu hiển thị **Messages available = 0**, **Messages in flight = 0**. Đây là snapshot, không chứng minh đã thử lỗi/recovery.
3. Mở **Configuration**: retention **14 ngày**. Không poll nội dung, purge hoặc gửi message thử.

![SQS: số message tại lần thu / SQS message snapshot](../../../../images/jd-match-cv/e2e-2026-11-30/36-sqs-queue-list.jpg)

![SQS retention 14 ngày / SQS 14-day retention](../../../../images/jd-match-cv/e2e-2026-11-30/37-sqs-configuration.jpg)

### 4. Chuẩn bị đối chiếu E2E

Trước khi nộp CV giả ở mục sau, ghi mốc thời gian và kiểm tra **Lambda → Monitor → View CloudWatch logs** của worker. Sau khi nộp, đối chiếu item đơn, `fileKey`, phiên bản tiêu chí và trạng thái cuối. API và worker có request ID riêng; không ghép chúng thành một request ID duy nhất.

**Kết quả cần kiểm tra:** mapping đúng và worker có thể xử lý đơn PDF của lần thử. Mapping Enabled hoặc queue rỗng khi chưa có đơn không chứng minh worker đã chạy. Lần thu 30/11 đã có item `reviewState=completed`, object S3 khớp checksum và invocation worker cùng cửa sổ thời gian; xem 5.4.8-C. Chưa chạy lỗi/retry/recovery drill.

### Tài liệu tham khảo

- [Lambda với DynamoDB Streams](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html)
- [Xử lý lỗi DynamoDB event source](https://docs.aws.amazon.com/lambda/latest/dg/services-dynamodb-errors.html)
- [Worker của dự án](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/backend/review-worker.mjs)
