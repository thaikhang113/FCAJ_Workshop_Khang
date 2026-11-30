---
title: "Dọn dẹp tài nguyên lab"
date: 2026-11-30T00:00:00+07:00
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## 1. Phạm vi và cảnh báo

Hướng dẫn này dành riêng cho **lab dùng một lần** có stack `jd-match-cv-workshop` và stack artifact `jd-match-cv-workshop-artifacts`, tại `ap-southeast-1`. Đây là tên lab được hướng dẫn; không xác nhận hai stack này đã được tạo. Hệ thống đang phục vụ demo dùng stack `jd-match-cv-demo` và `jd-match-cv-demo-artifacts`.

> **Dừng trước mọi thao tác xóa.** Xác nhận đúng AWS account, region, cả tên stack, chủ sở hữu từng tài nguyên, dữ liệu cần giữ và chi phí còn phát sinh. Chỉ tiếp tục nếu stack lab thuộc môi trường cô lập, không phục vụ người dùng và được phép xóa. Không chọn stack demo/production.

Các bước dưới đây là **hướng dẫn dự kiến**, không phải bằng chứng cleanup đã chạy. Trang này không thực hiện hay xác nhận việc xóa tài nguyên AWS.

## 2. Kiểm kê trước cleanup

### Bước 1 — Mở đúng stack

1. Đăng nhập AWS Console bằng danh tính được cấp quyền. Chọn **Asia Pacific (Singapore), `ap-southeast-1`**.
2. Mở **CloudFormation → Stacks**. Tìm chính xác `jd-match-cv-workshop`; mở **Stack info**.
3. Đối chiếu tên, region, trạng thái, thời gian cập nhật và Tags với hồ sơ lab. Nếu account, owner hoặc stack khác dự kiến, dừng.

**Ảnh cần bổ sung — `MISSING EVIDENCE`:** Console thật hiển thị stack lab, region và tags đã che dữ liệu nhạy cảm. Chưa có ảnh phù hợp; ảnh stack trong thư mục Cleanup hiện tại là của lab mẫu khác.

### Bước 2 — Ghi nhận tài nguyên và phụ thuộc

1. Trong stack app, chụp/ghi **Resources**, **Outputs** và **Events**; mở **Template** hoặc **Template tab** để rà `DeletionPolicy` và `UpdateReplacePolicy` trên từng resource. Không suy ra policy từ tên tài nguyên.
2. Lặp lại bước trên cho `jd-match-cv-workshop-artifacts`. Output `ArtifactBucketName` là cách xác định bucket artifact; không đoán physical ID.
3. Từ logical/physical ID đã xác minh, rà các resource được template triển khai: Lambda và Function URL, DynamoDB, S3, DynamoDB Streams/event source mapping, SQS, CloudWatch và IAM. Kiểm tra từng dịch vụ trong đúng region; IAM là dịch vụ global.
4. Lập danh sách resource có thể được giữ lại, resource dùng chung và phụ thuộc còn sống. Stack biến mất không chứng minh mọi resource đã biến mất.

**Ảnh cần bổ sung — `MISSING EVIDENCE`:** Stack lab thật với Resources, Outputs, Events và policy từ template. Chưa có ảnh cleanup lab; không dùng ảnh Route 53, stack hay bucket thuộc workshop mẫu.

## 3. Quyết định dữ liệu cần giữ

### Bước 3 — Chốt retention trước khi xóa

1. Chủ dữ liệu quyết định dữ liệu lab nào cần giữ hoặc xóa; kiểm tra CV, hồ sơ ứng tuyển, bảng DynamoDB, object S3, log, queue và artifact cần cho đối soát/rollback.
2. Xác minh PITR, backup, S3 Versioning và Object Lock ngay trên resource lab trước khi chọn phương án. Bằng chứng hiện có của môi trường demo ghi DynamoDB PITR **Off**; không dùng trạng thái này để kết luận về lab.
3. Phương thức export/backup và trạng thái versioning của lab **chưa xác minh**, vì vậy trang này không đưa lệnh backup hay quy trình xóa version. Nếu cần giữ dữ liệu, dừng và lập, kiểm tra phương án sao lưu phù hợp trước khi xóa.
4. Không đưa CV cá nhân, credentials, cookies, email thật, account ID hoặc ARN nhạy cảm vào ảnh. Chỉ dùng dữ liệu giả trong ảnh minh họa.

**Ảnh cần bổ sung — `MISSING EVIDENCE`:** Cấu hình retention/backup của tài nguyên lab, sau khi che thông tin định danh. Không có ảnh hiện trạng lab.

## 4. Xóa stack lab theo dependency

### Bước 4 — Xác nhận app stack có thể xóa

1. Chỉ sau khi hoàn tất kiểm kê và quyết định dữ liệu, mở lại **CloudFormation → Stacks → `jd-match-cv-workshop` → Resources**.
2. Đọc policy của từng resource trong template đã triển khai. Nếu bảng, CV bucket, log hoặc resource khác có `Retain`, policy không rõ, resource dùng chung, hay dữ liệu chưa được chốt: **dừng, không xóa stack**.
3. Nếu stack và toàn bộ nội dung thuộc lab bỏ được, chọn **Delete** trong CloudFormation, xác nhận đúng stack. Không xóa bằng tên gần giống hoặc từ danh sách nhiều stack.
4. Theo dõi **Events** đến trạng thái kết thúc. `DELETE_COMPLETE` xác nhận thao tác stack hoàn tất; kiểm tra resource retained và `DELETE_FAILED` riêng ở bước 6.

**Ảnh cần bổ sung — `MISSING EVIDENCE`:** Màn hình xác nhận stack lab trước thao tác (không bấm xác nhận trong lúc thu ảnh). Không có ảnh cleanup lab.

### Bước 5 — Xử lý artifact stack riêng

Stack artifact quản lý bucket dùng để lưu gói triển khai. Hai stack là stack riêng; xử lý app stack trước để giữ gói cần cho rollback cho đến khi không còn cần. Tài liệu template ghi bucket có `DeletionPolicy: Retain`, `UpdateReplacePolicy: Retain`, lifecycle xóa object sau 30 ngày và abort multipart upload sau 1 ngày. Do đó xóa stack artifact có thể **giữ bucket và tiếp tục phát sinh phí**; lifecycle không phải xác nhận bucket đã rỗng.

1. Chỉ xử lý sau khi app stack đã được rà xong, không còn rollback cần thiết và bucket đã đối chiếu bằng Output `ArtifactBucketName`.
2. Kiểm tra bucket đúng region và resource ownership. Xác minh **Versioning** và **Object Lock** trong S3 trước mọi thao tác với object.
3. Nếu versioning bật, Object Lock có cấu hình, hoặc trạng thái chưa rõ: dừng. Hướng dẫn hiện tại chưa xác minh thủ tục xóa an toàn các phiên bản/retention đó.
4. Nếu bucket còn package cần giữ, không làm rỗng. Nếu được phép xóa và đã xác minh không có versioning/Object Lock, mới thực hiện thủ công trong đúng bucket đã đối chiếu; sau đó xác minh nội dung trước khi quyết định bước tiếp. Không gỡ Retain hay xóa bucket trong hướng dẫn này.

**Ảnh cần bổ sung — `MISSING EVIDENCE`:** Bucket artifact lab thật, tên lấy từ Output, cùng trạng thái versioning/object retention. Chưa có ảnh đủ điều kiện; ảnh `delete-s3.png` là của lab mẫu khác.

## 5. Xác minh sau cleanup

### Bước 6 — Rà trạng thái thực tế

1. Mở CloudFormation, lưu **Events** và **Resources** cuối cùng của từng stack. Ghi rõ `DELETE_COMPLETE`, lỗi `DELETE_FAILED` và resource được giữ lại; không mô tả trạng thái dự kiến như kết quả thật.
2. Đối chiếu các physical ID đã ghi với Lambda/Function URL, DynamoDB, S3, event source mappings, SQS, CloudWatch log groups/alarms và IAM. Xác định resource còn lại thuộc lab, dùng chung hay chưa giải thích.
3. Với lỗi xóa, đọc status reason và dependency; không lặp thao tác xóa mù. Giữ lại tài nguyên retained hoặc thất bại cho đến khi owner quyết định cách xử lý.
4. CloudWatch logs/retained resources có thể còn tồn tại; trang này chưa xác minh toàn bộ retention của lab. Billing/Cost Explorer có độ trễ, nên kiểm tra lại sau khi dữ liệu chi phí cập nhật.

**Kết quả xác minh cleanup lab thực tế (30/11/2026 — chạy kiểm chứng trên AWS Free Plan cá nhân tại `ap-southeast-2` dùng cùng template `infra/template.yaml` & `infra/artifacts.yaml`, giữ nguyên production `ap-southeast-1`):**

- Đã làm rỗng `CvBucket` (3 objects → 0 objects), xóa stack ứng dụng `jd-match-cv-workshop` đạt `DELETE_COMPLETE` (Function URL trả `403`, bảng DynamoDB `jd-match-cv-workshop`, 2 hàm Lambda `-api`/`-review`, SQS queue và 3 CloudWatch Alarms đều đã xóa sạch).
- Đã xóa stack `jd-match-cv-workshop-artifacts` đạt `DELETE_COMPLETE`, xác nhận `ArtifactBucket` vẫn được giữ lại theo `DeletionPolicy: Retain`, sau đó làm rỗng 2 gói artifact và xóa thủ công bucket thành công.

![CloudFormation hiển thị cả hai stack lab ở trạng thái DELETE_COMPLETE](../../../images/jd-match-cv/cleanup/01-cloudformation-deleted.png)

![Amazon S3 xác nhận 0 bucket còn sót sau khi làm rỗng và xóa cả CvBucket lẫn ArtifactBucket](../../../images/jd-match-cv/cleanup/02-s3-buckets-empty.png)

![AWS Lambda xác nhận không còn jd-match-cv-workshop-api và jd-match-cv-workshop-review](../../../images/jd-match-cv/cleanup/03-lambda-functions-clean.png)

## 6. Production — ghi chú retirement, chưa thực hiện

Production vẫn cần cho demo/video. Không dùng các bước xóa lab ở trên cho `jd-match-cv-demo` hoặc `jd-match-cv-demo-artifacts`. Chưa dừng dịch vụ, xóa stack, bucket, dữ liệu, log, queue, alarm, IAM hay cấu hình production.

Trước khi lập kế hoạch retirement riêng, chủ dự án cần duyệt thời điểm ngừng dịch vụ, thông báo người dùng, retention dữ liệu, phạm vi resource, kế hoạch rollback và người chịu trách nhiệm. Kiểm kê lại account/region, template, Outputs, Tags, Events và policy thực tế tại thời điểm đó. Resource có `Retain` vẫn có thể phát sinh phí; budget là cảnh báo, không phải giới hạn chi tiêu.

### Tài liệu tham khảo

- [Hướng dẫn deployment AWS của workshop](../5.4-AWS/)
- [Xóa CloudFormation stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-delete-stack.html)
- [DeletionPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html)
- [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
