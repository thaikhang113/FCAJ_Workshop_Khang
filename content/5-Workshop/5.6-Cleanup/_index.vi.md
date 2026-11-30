---
title: "Dọn dẹp tài nguyên"
date: 2026-11-30T00:00:00+07:00
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

#### Dọn dẹp tài nguyên

Chúc mừng bạn đã hoàn thành workshop **JD Match CV** trên AWS!  
Trong bài thực hành này, bạn đã triển khai một nền tảng tuyển dụng Serverless hoàn chỉnh với **AWS Lambda + Function URL**, **Amazon DynamoDB (+ 2 GSI & Streams)**, **Amazon S3 (private)**, **Review Worker Lambda**, **Amazon SQS Failure Queue**, **Amazon CloudWatch Logs & 3 Alarms** bằng **AWS SAM / CloudFormation**.

Để tránh phát sinh chi phí không cần thiết sau khi hoàn thành kiểm thử lab, hãy thực hiện dọn dẹp sạch toàn bộ tài nguyên theo đúng trình tự sau:

#### Các bước dọn dẹp

1. **Làm rỗng S3 CV Bucket (`CvBucket`) trước khi xóa stack ứng dụng:**
   - Mở bảng điều khiển **Amazon S3 → Buckets**, chọn bucket lưu CV của stack lab (`jd-match-cv-workshop-cvbucket-*`).
   - Chọn **Empty**, nhập `permanently delete` để xóa toàn bộ tệp CV giả lập *(hoặc chạy lệnh `aws s3 rm s3://<CvBucketName> --recursive`)*. Bước này giúp tránh lỗi `BucketNotEmpty` khi CloudFormation xóa stack.

2. **Xóa hai CloudFormation Stack của bài lab theo đúng thứ tự phụ thuộc:**
   - Mở bảng điều khiển **AWS CloudFormation → Stacks**.
   - Chọn stack ứng dụng **`jd-match-cv-workshop`**, bấm **Delete** và chờ trạng thái chuyển sang **`DELETE_COMPLETE`** *(CloudFormation sẽ tự động xóa 2 hàm Lambda, Function URL, bảng DynamoDB, `CvBucket`, DynamoDB Event Source Mapping, SQS Failure Queue, IAM Roles và 3 CloudWatch Alarms)*.
   - Tiếp theo, chọn stack **`jd-match-cv-workshop-artifacts`**, bấm **Delete** và chờ đạt **`DELETE_COMPLETE`**.

![Hai stack CloudFormation của bài lab đạt trạng thái DELETE_COMPLETE](../../../images/jd-match-cv/cleanup/01-cloudformation-deleted.png)

3. **Làm rỗng và xóa S3 Artifact Bucket (giữ lại bởi `DeletionPolicy: Retain`):**
   - Trong `infra/artifacts.yaml`, `ArtifactBucket` được cấu hình `DeletionPolicy: Retain` nên vẫn tồn tại sau khi xóa stack.
   - Mở bảng điều khiển **Amazon S3 → Buckets**, chọn `jd-match-cv-workshop-artifacts-artifactbucket-*`, bấm **Empty** để dọn sạch gói triển khai, sau đó bấm **Delete** và xác nhận xóa bucket.
   - Kiểm tra lại danh sách S3 không còn bucket nào của bài lab sót lại.

![Amazon S3 hiển thị 0 bucket sau khi làm rỗng và xóa sạch CvBucket và ArtifactBucket](../../../images/jd-match-cv/cleanup/02-s3-buckets-empty.png)

4. **Kiểm tra xác minh lần cuối trên AWS Console:**
   - Mở **AWS Lambda → Functions** (cùng **DynamoDB → Tables**, **SQS → Queues** và **CloudWatch → Alarms**) để xác nhận `jd-match-cv-workshop-api`, `jd-match-cv-workshop-review`, bảng `jd-match-cv-workshop` và các tài nguyên liên quan đã bị xóa hoàn toàn.

![AWS Lambda xác nhận không còn jd-match-cv-workshop-api và jd-match-cv-workshop-review](../../../images/jd-match-cv/cleanup/03-lambda-functions-clean.png)

*(Ghi chú: Toàn bộ bước xóa trên được thực hiện và chụp xác minh trực tiếp trên môi trường lab độc lập `jd-match-cv-workshop` để giữ nguyên bản demo/production của nhóm phục vụ nghiệm thu.)*
