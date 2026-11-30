---
title: "Bản đề xuất"
date: 2026-11-30T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# JD Match CV — Nền tảng tuyển dụng serverless

### 1. Executive Summary

JD Match CV hỗ trợ khách tra cứu việc, ứng viên quản lý CV và nộp đơn, HR quản lý tuyển dụng theo công ty. Mục tiêu là tập trung JD, phiên bản hồ sơ, trạng thái và trao đổi để HR có đủ thông tin đối chiếu. Phương pháp đang hoạt động là rubric/từ khóa và bằng chứng văn bản, cần người tuyển dụng xác nhận. Không công bố mô hình NLP đã triển khai hoặc điểm chính xác chưa đo.

### 2. Problem Statement

CV và JD thường nằm ở nhiều nơi; thay tiêu chí khi đã nhận hồ sơ làm việc đánh giá mất nhất quán. Chia sẻ CV không đúng quyền gây rủi ro riêng tư. Điểm từ khóa cũng không xác minh được ứng viên khai đúng kinh nghiệm. Phạm vi đồ án giải quyết luồng dữ liệu, quyền và khả năng truy vết; HR quyết định tuyển dụng và xác minh thông tin.

### 3. Solution Architecture

![JD Match CV — kiến trúc triển khai](../../images/jd-match-cv/current-architecture-draft.svg)

*Kiến trúc JD Match CV triển khai tại Singapore (ap-southeast-1).*

| Thành phần | Lựa chọn và lý do |
|---|---|
| AWS Lambda / Function URL | API và web chung origin; mô hình trả theo sử dụng, ứng dụng tự xác thực. AuthType NONE không có nghĩa mọi API đều được truy cập. |
| Amazon DynamoDB | Metadata tài khoản, công ty, JD, đơn; hai GSI scope/secondary, on-demand và Streams. |
| Amazon S3 | CV/logo private, Block Public Access và SSE-S3; gói triển khai ở bucket riêng. |
| AWS IAM | API và worker có execution role riêng, quyền theo bảng/index/prefix cần dùng. |
| Amazon CloudWatch | Logs giữ 7 ngày, metrics và ba alarm; alarm hiện chưa có action gửi thông báo. |
| Amazon SQS | Nhận thông tin lỗi sau retry/tuổi event của stream mapping; không phải queue tiếp nhận toàn bộ CV. |
| AWS CloudFormation / AWS SAM | Hạ tầng có template, artifact và change set có thể review. |
| AWS Budgets | Cảnh báo account 5 USD/tháng, không tự ngắt chi tiêu. |

Luồng chính: trình duyệt gọi Function URL; API kiểm tra phiên và company scope, lưu tệp S3 và metadata DynamoDB. Application INSERT phù hợp bộ lọc làm Streams kích hoạt review worker. Worker đọc PDF và snapshot tiêu chí, cập nhật kết quả có điều kiện. CloudWatch quan sát; SQS nhận metadata lỗi không xử lý được. Không có API Gateway, CloudFront, VPC hoặc NAT Gateway trong kiến trúc triển khai này.

### 4. Technical Implementation

Frontend React 19/TypeScript/Vite/CSS; backend Node.js 22 ESM. Local dùng SQLite, cloud dùng DynamoDB/S3 qua adapter. Dữ liệu local và cloud không tự đồng bộ. Ngày đăng ISO 8601 giữ nguyên khi sửa JD, định dạng theo Asia/Ho_Chi_Minh. CV gắn phiên bản; đơn giữ snapshot JD/tiêu chí để đối chiếu về sau.

**Baseline:** Basic tại backup/basic-before-intermediate, commit 46b4cdc. **Current local:** main 2390f68, gồm R54/R55 hồ sơ và sáng/tối. **Current AWS:** W62 code 5f3bf15, hai Lambda Node22/x86_64, API 512 MB/30 giây, worker 512 MB/60 giây. **Target:** cloud E2E được duyệt, document-worker cloud và matching V2 còn thiếu. **Future:** OCR/NLP/semantic, CDN chỉ sau nhu cầu và đo đạc. Không coi các hướng này đã triển khai.

### 5. Timeline & Milestones

| Giai đoạn | Thời gian | Nội dung |
|---|---|---|
| Làm quen chương trình và nền tảng AWS | Tuần 1–2 | Kế hoạch: tìm hiểu FCAJ Portal, AWS Console, IAM, S3, Lambda và DynamoDB. |
| Xác định đề tài và phát triển ứng dụng | Tuần 3–9 | Kế hoạch: yêu cầu nghiệp vụ, thiết kế dữ liệu và xây dựng JD Match CV. |
| Kiểm thử và triển khai | 30/11/2026 | Có kết quả kiểm thử local, CI và biên bản cập nhật stack AWS. |

### 6. Budget Estimation

#### Dự toán chi phí MVP trên AWS Pricing Calculator (30/11/2026)

| Dịch vụ AWS | Cấu hình chính | Chi phí ước tính / tháng (USD) |
|---|---|---:|
| AWS Lambda (API + Review Worker) | Node.js 22, 512 MB, x86_64 | 0.21 |
| Amazon DynamoDB | On-Demand, bảng chính + 2 GSI + Streams | 0.42 |
| Amazon S3 | Standard, 2 bucket private (CV/logo & artifact) | 0.08 |
| Amazon CloudWatch | Standard Logs, Metrics & 3 Alarms | 0.77 |
| Amazon SQS | Failure destination queue | 0.00 |
| Data Transfer | Singapore (`ap-southeast-1`) → Internet (5 GB) | 0.60 |
| **Tổng dự toán (On-Demand, chưa trừ Free Tier)** | **Upfront: 0.00 USD · 12 tháng: 24.96 USD** | **2.08** |

- Liên kết dự toán công khai: [AWS Pricing Calculator — JD Match CV (Singapore MVP)](https://calculator.aws/#/estimate?id=29d1ac87c73803a97c602642ba601f9f97988ba8) *(chi tiết giả định và file CSV/JSON xuất trực tiếp xem tại mục 5.5)*.

#### Chi phí ghi nhận thực tế trên AWS Cost Explorer

Đối chiếu trực tiếp AWS Cost Explorer ngày **30/11/2026**. Truy vấn từ 29/11 đến trước 01/12/2026 theo UTC, lọc region **ap-southeast-1**; dữ liệu trả về hiện có ngày **29/11/2026**, tương ứng từ 07:00 ngày 29/11 đến 07:00 ngày 30/11 theo giờ Việt Nam. AWS vẫn đánh dấu **Estimated**; số liệu ngày 30/11 chưa xuất hiện trong lần truy vấn này.

| Dịch vụ | Loại sử dụng AWS ghi nhận tại Singapore | Unblended cost (USD) |
|---|---|---:|
| AWS Lambda | 242 requests; 17,023 GB-s | 0,00 |
| Amazon DynamoDB | 838 read request units; 719 write request units; 1 Streams request | 0,00 |
| Amazon S3 | 31 Tier 1 requests; 189 Tier 2 requests | 0,00 |
| Amazon SQS | 17 requests | 0,00 |
| Amazon CloudWatch | Có dữ liệu sử dụng alarm và log ingestion | 0,00 |
| AWS CloudFormation | 42 resource operations | 0,00 |

Mức 0,00 USD là số AWS đang ghi nhận ở độ chính xác hai chữ số thập phân, chưa phải hóa đơn chốt hoặc chi phí vận hành trước ưu đãi. Stack đã gắn tag Project=JDMatchCv, nhưng Cost Explorer trả nhóm Project chưa phân bổ; vì vậy bảng trên phản ánh tài khoản tại Singapore, chưa tách riêng từng tài nguyên của dự án. Lượng sử dụng DynamoDB chưa tách table và GSI; nhóm request S3 cũng chưa tách từng bucket. Dữ liệu có thể thay đổi khi AWS cập nhật, áp dụng ưu đãi hoặc điều chỉnh làm tròn.

Hệ thống dùng Lambda theo request/thời gian thực thi, DynamoDB on-demand và S3 theo dung lượng/request. Logs giữ 7 ngày, artifact có vòng đời 30 ngày; ba alarm và dữ liệu còn lưu vẫn có thể phát sinh phí khi không có người truy cập. Cảnh báo ngân sách 5 USD/tháng không tự chặn chi tiêu. Mỗi thay đổi về hạ tầng hoặc thử tải cần dự toán theo lượng sử dụng tương ứng.

- [Dữ liệu Cost Explorer theo dịch vụ và usage type](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-11-30-singapore-service-usage-daily.json)
- [Đối chiếu phân bổ tag Project](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-11-30-singapore-project-tag-cost.json)
- [AWS Cost Explorer: thời gian cập nhật dữ liệu](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- [Cost Explorer GetCostAndUsage API](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html)

### 7. Risk Assessment

| Rủi ro | Biện pháp / giới hạn hiện tại |
|---|---|
| CV khai sai hoặc từ khóa thiếu ngữ cảnh | Hiển thị bằng chứng, chuyển xem thủ công; HR phỏng vấn/xác minh, không tự động tuyển/loại. |
| Truy cập chéo công ty | Kiểm tra phiên, role, ownership ở backend và quyền tải từng CV; chưa cloud E2E đủ mọi nhánh. |
| Sửa tiêu chí sau khi nhận hồ sơ | Khóa phiên bản sau lần nộp đầu; snapshot/conditional transaction tránh race. |
| Event trùng, worker lỗi, stream hết retention | Idempotency/conditional update, retry hữu hạn, alarm và failure destination; phải kiểm tra record nguồn trước replay. |
| Giới hạn concurrency, xử lý PDF dài | Quota quan sát gần nhất 10, chưa thử tải; document parsing cloud còn synchronous trong API. |
| Phí tăng do request/ảnh/storage | Ngân sách cảnh báo, tối ưu asset và kế hoạch đo có giới hạn; không hứa trần phí tự động. |
| Mất dữ liệu/rollback nhầm | Không reset DB; backup dữ liệu riêng, code rollback không khôi phục dữ liệu. PITR chưa bật ở bản ghi W62. |

### 8. Expected Outcomes

Hệ thống tuyển dụng có luồng guest/candidate/HR rõ, CV private, tiêu chí nhất quán và trạng thái một chiều. Local có kết quả lint/types/77 tests/build; W62 có public canary, chưa nghiệm thu cloud E2E đăng nhập/worker. Các hạng mục tiếp theo gồm kiểm thử đầy đủ luồng ứng tuyển trên AWS và hoàn thiện tài liệu hướng dẫn EN/VI. Không cam kết mức tiết kiệm, hiệu năng tải lớn hoặc độ chính xác mô hình chưa đo.

### Tài liệu tham khảo

- [R55: lint, types, 77 tests, build](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/verification/2026-11-30-r55-check.txt)
- [W62: AWS rollout and limits](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/AWS_ROLLOUT_2026-11-30.md)
- [CI main](https://github.com/HauTrungThanh/JD-Match-Cv/actions/runs/46308106292)
- [Worklog evidence index](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/worklog/EVIDENCE_INDEX.md)
- [AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Lambda pricing](https://aws.amazon.com/lambda/pricing/)
- [DynamoDB pricing](https://aws.amazon.com/dynamodb/pricing/on-demand/)
- [S3 pricing](https://aws.amazon.com/s3/pricing/)
- [CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [FCAJ standards](https://hcm-rules.awsfcaj.com/project/standard)
