---
title: "Xác minh DynamoDB, S3 và IAM"
date: 2026-11-30T00:00:00+07:00
weight: 5
chapter: false
pre: " <b> 5.4.5. </b> "
---

### 1. Kiểm tra DynamoDB

Từ **CloudFormation → Resources → JobTable**, mở bảng ứng dụng. Trong **DynamoDB → Tables → bảng của stack**, đối chiếu:

| Vị trí | Giá trị cần kiểm tra |
| --- | --- |
| Overview / General information | Table status `Active`, partition key `key` kiểu String |
| Capacity | On-demand (`PAY_PER_REQUEST`) |
| Indexes | Hai GSI `scope` và `secondary`, khóa String cùng tên, projection `ALL`, trạng thái Active |
| Additional settings / TTL | Thuộc tính `expires`; TTL có thể cần thời gian để chuyển trạng thái |
| Exports and streams | DynamoDB Streams bật `KEYS_ONLY` khi async được bật |

Không chỉnh tên khóa/index trực tiếp trong Console. Nếu khác template, ghi nhận khác biệt và rà change set thay vì tạo index mới để ảnh trông giống tài liệu.

**Ảnh 5.4.5-A — DynamoDB của stack, chụp 30/11/2026.**

1. Mở bảng `jd-match-cv-demo`, chọn **Settings**: partition key `key` String, capacity **On-demand**. Console ghi **PITR Off**; chưa có bằng chứng backup/restore.
2. Chọn **Indexes**: hai GSI `scope`, `secondary` ở **Active**.
3. Chọn **Exports and streams**: stream **Key attributes only** (`KEYS_ONLY`), trigger worker **Enabled / OK**. TTL `expires` đã ghi nhận On. Không đọc bảng user/session.

![DynamoDB Settings và PITR Off / DynamoDB Settings and PITR Off](../../../../images/jd-match-cv/e2e-2026-11-30/18-dynamodb-settings.jpg)

![Hai GSI Active / Both GSIs Active](../../../../images/jd-match-cv/e2e-2026-11-30/19-dynamodb-indexes.jpg)

![Stream KEYS_ONLY và trigger / KEYS_ONLY stream and trigger](../../../../images/jd-match-cv/e2e-2026-11-30/20-dynamodb-stream.jpg)

### 2. Kiểm tra bucket CV/logo

Mở bucket theo output `CvBucketName`. Trong **Permissions**, xác nhận bốn Block Public Access bật, Object Ownership là Bucket owner enforced và policy từ chối request không TLS. Trong **Properties**, xác nhận SSE-S3/AES256.

Prefix `cv/` và `logos/` được ứng dụng tạo khi ghi object, không nhất thiết xuất hiện trong bucket trống. CV được API kiểm tra quyền rồi đọc từ S3; không đổi bucket thành public để HR tải được file. Chưa có object trước khi seed/upload không phải lỗi triển khai.

**Ảnh 5.4.5-B — bucket CV private và object PDF được mã hóa.**

1. Mở bucket `jd-match-cv-demo-cvbucket-msge9gz7gkvk` từ Output `CvBucketName`.
2. Chọn **Permissions**: **Block all public access = On**.
3. Mở object CV giả → **Properties → Server-side encryption settings**: **SSE-S3**. Đây là mã hóa của object thật; không dùng ảnh này để khẳng định đã thử truy cập trái quyền hoặc đã chụp toàn bộ bucket policy.

![Bucket CV chặn public / CV bucket blocks public access](../../../../images/jd-match-cv/e2e-2026-11-30/25-s3-block-public-access.jpg)

![CV giả: SSE-S3 và CRC32 / Synthetic CV encryption and CRC32](../../../../images/jd-match-cv/e2e-2026-11-30/24-s3-object-encryption.jpg)

### 3. Kiểm tra execution role

Mở **Lambda → API function → Configuration → Permissions → Execution role**, sau đó mở policy trong IAM. Làm tương tự cho worker.

| Role | Phạm vi cần đối chiếu |
| --- | --- |
| API | Get/Put/Update/Delete/ConditionCheckItem trên đúng bảng; Query đúng hai GSI; Get/Put/Delete object dưới `cv/*`, `logos/*`; ghi log của API |
| Worker | Get/Update trên bảng; đọc stream; Get object dưới `cv/*`; SendMessage tới đúng failure queue; ghi log của worker |

`dynamodb:ListStreams` ở worker dùng Resource `*` với điều kiện region trong template; không vì dòng này mà cấp thêm wildcard cho mọi hành động. Role runtime không phải quyền đăng nhập HR. Quyền công ty, đơn và CV còn phải được backend kiểm tra.

**Ảnh 5.4.5-C — hai role runtime riêng biệt.**

1. Mở **Lambda → Configuration → Permissions**, theo execution role API vào IAM. Mở preview policy `ApiDataAccess`; có `dynamodb:ConditionCheckItem`.
2. Lặp lại với worker, role `ReviewWorkerRole`, preview policy `ReviewOnly`.
3. Policy worker đã đọc: Get/Update đúng bảng, đọc đúng stream, `s3:GetObject` dưới `cv/*`, SendMessage đúng failure queue và log riêng. `ListStreams` dùng `Resource="*"` kèm `aws:RequestedRegion=ap-southeast-1`. Ảnh preview chỉ hiện phần đang cuộn; không phải full security audit.

![API: policy ApiDataAccess / API policy](../../../../images/jd-match-cv/e2e-2026-11-30/35-api-iam-policy.jpg)

![Worker: role riêng / Separate worker role](../../../../images/jd-match-cv/e2e-2026-11-30/53-worker-iam-policy.jpg)

![Worker: statement DynamoDB / Worker DynamoDB statements](../../../../images/jd-match-cv/e2e-2026-11-30/55-worker-policy-statements.jpg)

**Kết quả cần kiểm tra:** bảng/index/stream đúng, S3 private và API/worker có role riêng theo template. Kiểm tra Console chỉ xác minh cấu hình; kiểm tra truy cập thật nằm ở mục E2E.

### Tài liệu tham khảo

- [DynamoDB global secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)
- [DynamoDB Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html)
- [S3 encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingServerSideEncryption.html)
- [Lambda execution role](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)
