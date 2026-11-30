---
title: "Điều kiện tiên quyết"
date: 2026-11-30T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### Điều kiện tiên quyết

- Git; Node.js 22.13+ (bản ghi dự án: 22.23.5); npm; PowerShell trên Windows.
- Hugo extended 0.134.3 cho báo cáo này, tách khỏi ứng dụng Node.
- Demo local không cần AWS credentials. Chỉ dùng tin và CV giả, không dùng hồ sơ cá nhân.
- Với lab AWS đã duyệt: account, region Singapore ap-southeast-1, AWS CLI v2, SAM CLI, danh tính triển khai tạm thời được cấp quyền và ngân sách đã review. Có thể dùng IAM Identity Center nếu đã cấu hình; bản ghi triển khai dùng aws login, chưa xác minh SSO.
- Cần quyền CloudFormation/IAM/Lambda/DynamoDB/S3/CloudWatch/SQS phù hợp template. Quyền deploy khác quyền runtime. Không cấp administrator wildcard để làm nhanh hoặc commit credentials.

### Mã nguồn và môi trường

Báo cáo pin commit 2390f68; main mới hơn có thể khác. W62 dùng application code 5f3bf15; deploy mới không phải tái lập byte-for-byte W62 trừ khi đóng gói đúng revision đó.

Dùng lệnh clone/check-out ở trang sau. Đọc package.json, backend/lambda.mjs, backend/review-worker.mjs, backend/storage/aws-store.mjs và infra/template.yaml trước khi thay hạ tầng.

### Ranh giới bảo mật

Function URL public ở lớp transport (AuthType NONE). API phải kiểm tra phiên, role, origin khi ghi và quyền công ty/tài liệu. Biết URL không đồng nghĩa có quyền. S3 giữ private, Block Public Access, SSE-S3 và policy TLS-only. Không đưa CV thật, cookie, mật khẩu, access key, environment dump hoặc cache đăng nhập vào ảnh báo cáo.

### Tài liệu tham khảo

- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [AWS SAM deployment](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-deploy.html)
- [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [CLI sign-in tạm thời](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)
- [Profile IAM Identity Center](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)
