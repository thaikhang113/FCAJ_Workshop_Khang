---
title: "Tổng quan Workshop"
date: 2026-11-30T00:00:00+07:00
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### Giới thiệu và phạm vi

JD Match CV là hệ thống tuyển dụng cho ứng viên và HR theo công ty. Workshop bám source và biên bản W62, bao gồm giới hạn của chúng. Đây không phải lab S3 VPC Endpoint. Có thể tái lập local không cần AWS; tạo/cập nhật cloud cần phê duyệt riêng và có thể phát sinh phí.

![JD Match CV — kiến trúc triển khai](../../../images/jd-match-cv/current-architecture-draft.svg)

*Kiến trúc JD Match CV triển khai tại Singapore (ap-southeast-1).*

### Phân biệt phiên bản

| Phiên bản | Trạng thái |
|---|---|
| Basic 46b4cdc | Baseline giữ ở backup/basic-before-intermediate. |
| main 2390f68 | Bản bàn giao local mới nhất, gồm hồ sơ/CV/theme. |
| W62 application 5f3bf15 | Biên bản cloud 30/11/2026; chưa có UI R54/R55 mới hơn. |
| Target/future | Document-worker cloud, cursor/GSI mới, matching V2 và NLP chưa hoàn tất. |

### Luồng dữ liệu end-to-end

1. Khách xem projection công ty/JD công khai, không có tiêu chí nội bộ.
2. Ứng viên đăng nhập và nộp CV giả cho JD đã chọn; API kiểm tra dữ liệu và quyền.
3. Cloud adapter lưu object private ở S3 và metadata/snapshot ở DynamoDB.
4. Application INSERT phù hợp bộ lọc kích hoạt review Lambda qua DynamoDB Streams. Worker này review PDF của đơn; chưa phải worker nhập tài liệu tổng quát mới.
5. Cập nhật trạng thái có điều kiện để kiểm soát retry; lỗi trích văn bản cần xem thủ công. Application DOCX cần HR xem thủ công trong phạm vi cloud hiện tại.
6. HR xem đúng đơn được phép và chuyển trạng thái một chiều. Ứng viên xem lịch sử và trao đổi của mình.
7. CloudWatch logs/metrics và ba alarm quan sát xử lý; mapping có thể chuyển metadata lỗi sang SQS.

### Lý do chọn dịch vụ

Lambda giảm nhu cầu duy trì application server; DynamoDB lưu dữ liệu nghiệp vụ và phát event; S3 tách bytes CV khỏi metadata. IAM role runtime tách khỏi role web. CloudWatch/SQS phục vụ chẩn đoán/khôi phục; SAM/CloudFormation giúp review thay đổi. Budget account 5 USD chỉ cảnh báo. Không có CloudFront, API Gateway, VPC hoặc NAT Gateway đã triển khai.

- **Website Live Demo (AWS Production):** [JD Match CV — Lambda Function URL](https://rzknkxhn4fzh7jyinbmeckhtba0mwxmp.lambda-url.ap-southeast-1.on.aws/)

### Đối chiếu 5 trụ cột AWS Well-Architected Framework

| Trụ cột | Áp dụng thực tế trong kiến trúc JD Match CV |
|---|---|
| **Operational Excellence** | Toàn bộ hạ tầng quản lý qua AWS SAM/CloudFormation (`infra/template.yaml`, `infra/artifacts.yaml`), triển khai bằng Change Set có rà soát; tập trung log tại 2 CloudWatch Log Groups và 3 Alarms (`Errors`, `Backlog`, `DeadLetters`). |
| **Security** | Tách riêng 2 IAM Execution Roles theo nguyên tắc Least Privilege (`ApiExecutionRole`, `ReviewWorkerRole`), giới hạn prefix `cv/*`, `logos/*`; S3 bật Block Public Access, SSE-S3 (`AES256`), BucketOwnerEnforced và policy bắt buộc TLS; xác thực/phân quyền theo công ty ở backend. |
| **Reliability** | Xử lý đơn PDF bất đồng bộ qua DynamoDB Streams với `MaximumRetryAttempts=3`, `ReportBatchItemFailures`, cập nhật trạng thái có điều kiện (CAS) chống ghi đè, và chuyển metadata lỗi về SQS Failure Queue (retention 14 ngày). |
| **Performance Efficiency** | Phục vụ SPA nén sẵn Brotli/Gzip và REST API cùng origin qua Lambda Function URL (Node.js 22, 512 MB), giảm độ trễ và loại bỏ lớp proxy trung gian; truy vấn DynamoDB bằng 2 GSI (`scope`, `secondary`) thay vì Scan. |
| **Cost Optimization** | Dùng hoàn toàn Serverless trả theo lượt chạy (Lambda + DynamoDB On-Demand), không phát sinh phí cố định cho EC2/NAT Gateway/API Gateway; CloudWatch Logs giữ 7 ngày, Artifact Bucket tự xóa sau 30 ngày, dự toán MVP chỉ **2.08 USD/tháng** kèm Budget cảnh báo 5 USD/tháng. |

### Tiêu chí nghiệm thu có thể kiểm tra

Khách bị chặn API riêng tư; HR khác công ty bị chặn; đơn giữ đúng phiên bản CV và snapshot JD; trạng thái chỉ tiến tới. Tệp không hợp lệ trả lỗi có kiểm soát hoặc cần xem thủ công. Bằng chứng local và cloud phải tách riêng.

- [R55: lint, types, 77 tests, build](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/verification/2026-11-30-r55-check.txt)
- [W62: AWS rollout and limits](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/AWS_ROLLOUT_2026-11-30.md)
- [CI main](https://github.com/HauTrungThanh/JD-Match-Cv/actions/runs/46308106292)
- [Worklog evidence index](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/worklog/EVIDENCE_INDEX.md)
