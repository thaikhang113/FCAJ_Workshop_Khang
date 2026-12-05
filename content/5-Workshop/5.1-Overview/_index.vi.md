---
title: "Tổng quan Workshop"
date: 2026-11-30T00:00:00+07:00
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

Bạn sẽ chạy cùng một mã nguồn ở hai nơi:

| Môi trường | Website | Dữ liệu |
| --- | --- | --- |
| Máy cá nhân | Node.js phục vụ giao diện và API | SQLite và tệp local |
| AWS | Lambda phục vụ giao diện và API qua Function URL | DynamoDB và S3 riêng tư |

Stack **jd-match-cv-artifacts** tạo bucket chứa gói triển khai. Stack **jd-match-cv-demo** tạo website, kho dữ liệu và luồng **DynamoDB Streams → Lambda review**, với SQS nhận bản ghi xử lý lỗi. Mỗi môi trường có dữ liệu mẫu riêng.

**Hoàn thành khi:** web local hiển thị tin mẫu; hai stack AWS mới đạt **CREATE_COMPLETE**; URL trong **Outputs** mở được web; ứng viên nộp PDF và thấy trạng thái sau khi HR cập nhật.

- **Website Live Demo (AWS):** [JD Match CV — Lambda Function URL](https://rzknkxhn4fzh7jyinbmeckhtba0mwxmp.lambda-url.ap-southeast-1.on.aws/)
- **Mã nguồn dự án:** [Match-JD-CV trên GitHub](https://github.com/HauTrungThanh/Match-JD-CV)

![JD Match CV — kiến trúc triển khai](../../../images/jd-match-cv/current-architecture-draft.svg)

### Đối chiếu 5 trụ cột AWS Well-Architected Framework

| Trụ cột | Áp dụng thực tế trong kiến trúc JD Match CV |
|---|---|
| **Operational Excellence** | Toàn bộ hạ tầng quản lý qua AWS SAM/CloudFormation (`infra/template.yaml`, `infra/artifacts.yaml`), triển khai bằng Change Set; giám sát tập trung tại 2 CloudWatch Log Groups và 3 Alarms (`Errors`, `Backlog`, `DeadLetters`). |
| **Security** | Tách riêng 2 IAM Execution Roles theo nguyên tắc Least Privilege (`ApiExecutionRole`, `ReviewWorkerRole`), giới hạn prefix `cv/*`, `logos/*`; S3 bật Block Public Access, SSE-S3 (`AES256`), BucketOwnerEnforced và policy bắt buộc TLS; xác thực và phân quyền theo công ty tại backend. |
| **Reliability** | Xử lý đơn PDF bất đồng bộ qua DynamoDB Streams với `MaximumRetryAttempts=3`, `ReportBatchItemFailures`, cập nhật trạng thái có điều kiện (CAS) chống ghi đè, và chuyển metadata lỗi về SQS Failure Queue (retention 14 ngày). |
| **Performance Efficiency** | Phục vụ SPA nén sẵn Brotli/Gzip và REST API cùng origin qua Lambda Function URL (Node.js 22, 512 MB), loại bỏ lớp proxy trung gian; truy vấn DynamoDB bằng 2 GSI (`scope`, `secondary`) thay vì Scan. |
| **Cost Optimization** | Kiến trúc Serverless trả theo lượt dùng (Lambda + DynamoDB On-Demand), không phát sinh phí cố định EC2/NAT Gateway/API Gateway; CloudWatch Logs giữ 7 ngày, Artifact Bucket tự xóa sau 30 ngày, dự toán MVP **2.08 USD/tháng** kèm Budget cảnh báo 5 USD/tháng. |

Bắt đầu ở [5.2 — Điều kiện tiên quyết]({{< relref "5-Workshop/5.2-Prerequisites" >}}).
