---
title: "Bản đề xuất"
date: 2026-11-30T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# JD Match CV — Nền tảng tuyển dụng không máy chủ (serverless)

### 1. Tóm tắt đề xuất

JD Match CV hỗ trợ khách tra cứu việc, ứng viên quản lý CV và nộp đơn, nhân sự tuyển dụng quản lý hồ sơ theo công ty. Mục tiêu là tập trung JD, phiên bản hồ sơ, trạng thái và trao đổi để bộ phận nhân sự có đủ thông tin đối chiếu. Phương pháp hiện dùng bộ tiêu chí, từ khóa và bằng chứng văn bản; người tuyển dụng cần xác nhận kết quả. Báo cáo không tuyên bố đã triển khai mô hình NLP hoặc đạt độ chính xác chưa được đo.

### 2. Vấn đề cần giải quyết

CV và JD thường nằm ở nhiều nơi; thay tiêu chí sau khi nhận hồ sơ khiến việc đánh giá thiếu nhất quán. Chia sẻ CV sai quyền gây rủi ro riêng tư. Điểm từ khóa không xác minh được ứng viên khai đúng kinh nghiệm. Đồ án tập trung giải quyết luồng dữ liệu, quyền truy cập và khả năng truy vết; bộ phận nhân sự xác minh thông tin và quyết định tuyển dụng.

### 3. Kiến trúc giải pháp

![JD Match CV — kiến trúc triển khai](../../images/jd-match-cv/current-architecture-draft.svg)

*Kiến trúc JD Match CV triển khai tại Singapore (ap-southeast-1).*

| Thành phần | Lựa chọn và lý do |
|---|---|
| AWS Lambda / Function URL | API và web chung origin; chi phí tính theo mức sử dụng, ứng dụng tự xác thực. AuthType NONE không có nghĩa mọi API đều được truy cập. |
| Amazon DynamoDB | Lưu siêu dữ liệu tài khoản, công ty, JD và đơn ứng tuyển; dùng hai GSI theo phạm vi và mục đích phụ, chế độ on-demand và DynamoDB Streams. |
| Amazon S3 | CV/logo lưu riêng tư, Block Public Access và SSE-S3; gói triển khai ở bucket riêng. |
| AWS IAM | API và worker có execution role riêng, quyền theo bảng/index/prefix cần dùng. |
| Amazon CloudWatch | Nhật ký lưu 7 ngày, chỉ số giám sát và ba cảnh báo; các cảnh báo hiện chưa có hành động gửi thông báo. |
| Amazon SQS | Nhận thông tin lỗi sau các lần thử lại hoặc khi sự kiện vượt thời gian xử lý của stream mapping; đây không phải hàng đợi tiếp nhận toàn bộ CV. |
| AWS CloudFormation / AWS SAM | Mẫu hạ tầng, gói triển khai và change set để xem xét trước khi áp dụng. |
| AWS Budgets | Cảnh báo tài khoản 5 USD/tháng, không tự ngắt chi tiêu. |

Luồng chính: trình duyệt gọi Function URL; API kiểm tra phiên và phạm vi công ty, lưu tệp trong S3 cùng siêu dữ liệu trong DynamoDB. Bản ghi Application INSERT khớp bộ lọc sẽ kích hoạt DynamoDB Streams và worker xử lý. Worker đọc PDF cùng bản chụp tiêu chí tại thời điểm nộp, rồi cập nhật kết quả theo điều kiện. CloudWatch giám sát; SQS nhận siêu dữ liệu của lỗi không xử lý được. Kiến trúc đã triển khai không có API Gateway, CloudFront, VPC hoặc NAT Gateway.

### 4. Triển khai kỹ thuật

Giao diện dùng React 19/TypeScript/Vite/CSS; backend dùng Node.js 22 ESM. Môi trường local dùng SQLite; môi trường AWS dùng DynamoDB/S3 thông qua bộ chuyển đổi lưu trữ. Dữ liệu giữa hai môi trường không tự đồng bộ. Ngày đăng ISO 8601 giữ nguyên khi sửa JD và hiển thị theo Asia/Ho_Chi_Minh. CV được quản lý theo phiên bản; đơn ứng tuyển lưu bản chụp JD và tiêu chí tại thời điểm nộp để đối chiếu về sau.

**Mã nguồn hiện hành:** kho mã nguồn dự án [Match-JD-CV](https://github.com/HauTrungThanh/Match-JD-CV), nhánh `main`, commit `d350ca3a4cb40bd83214fe92adc490ac27f6a663`. **AWS:** stack website hiện có `jd-match-cv-demo` được cập nhật ngày 01/12/2026 qua change set `match-jd-cv-main-d350ca3-20261201`. Tên change set và trạng thái CloudFormation không tự xác minh mã băm của gói đang chạy. **Kiểm chứng:** minh chứng E2E ngày 30/11/2026 có trước lần cập nhật này; tài khoản nhân sự tải CV gặp lỗi xác thực, nên chưa thể kết luận commit mới đã qua E2E. Không tuyên bố hạng mục chưa đo là đã hoàn thành.

### 5. Tiến độ và các mốc

| Giai đoạn | Thời gian | Nội dung |
|---|---|---|
| Làm quen chương trình và nền tảng AWS | Tuần 1–2 | Kế hoạch: tìm hiểu FCAJ Portal, AWS Console, IAM, S3, Lambda và DynamoDB. |
| Xác định đề tài và phát triển ứng dụng | Tuần 3–9 | Kế hoạch: yêu cầu nghiệp vụ, thiết kế dữ liệu và xây dựng JD Match CV. |
| Kiểm thử và triển khai | 30/11–01/12/2026 | Ghi nhận E2E một phần ngày 30/11; cập nhật stack hiện có qua change set ngày 01/12. Chưa có minh chứng E2E sau cập nhật. |

### 6. Ước tính chi phí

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

Đối chiếu trực tiếp AWS Cost Explorer ngày **30/11/2026**. Truy vấn từ 29/11 đến trước 01/12/2026 theo UTC, lọc khu vực **ap-southeast-1**; dữ liệu trả về hiện có ngày **29/11/2026**, tương ứng từ 07:00 ngày 29/11 đến 07:00 ngày 30/11 theo giờ Việt Nam. AWS vẫn đánh dấu **Estimated (ước tính)**; số liệu ngày 30/11 chưa xuất hiện trong lần truy vấn này.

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

### 7. Đánh giá rủi ro

| Rủi ro | Biện pháp / giới hạn hiện tại |
|---|---|
| CV khai sai hoặc từ khóa thiếu ngữ cảnh | Hiển thị bằng chứng, chuyển xem thủ công; HR phỏng vấn/xác minh, không tự động tuyển/loại. |
| Truy cập chéo công ty | Backend kiểm tra phiên, vai trò, quyền sở hữu và quyền tải từng CV; chưa có kiểm chứng end-to-end trên AWS cho mọi nhánh. |
| Sửa tiêu chí sau khi nhận hồ sơ | Khóa phiên bản sau lần nộp đầu; snapshot/conditional transaction tránh race. |
| Event trùng, worker lỗi, stream hết retention | Idempotency/conditional update, retry hữu hạn, alarm và failure destination; phải kiểm tra record nguồn trước replay. |
| Giới hạn số tác vụ đồng thời và xử lý PDF dài | Hạn mức tài khoản quan sát gần nhất là 10; chưa thử tải. Trên AWS, API vẫn phân tích tài liệu đồng bộ. |
| Phí tăng do request/ảnh/storage | Ngân sách cảnh báo, tối ưu asset và kế hoạch đo có giới hạn; không hứa trần phí tự động. |
| Mất dữ liệu hoặc khôi phục nhầm phiên bản | Không đặt lại DB; sao lưu dữ liệu riêng vì khôi phục mã nguồn không khôi phục dữ liệu. Bản ghi AWS ngày 30/11/2026 cho biết PITR chưa được bật. |

### 8. Kết quả dự kiến

Hệ thống tuyển dụng cung cấp luồng khách/ứng viên/HR, lưu CV riêng tư, giữ phiên bản tiêu chí và truy vết trạng thái. Báo cáo có ghi nhận cập nhật stack AWS; kiểm chứng E2E sau cập nhật và luồng tải CV HR vẫn cần bổ sung minh chứng. Không cam kết mức tiết kiệm, hiệu năng tải lớn hoặc độ chính xác mô hình chưa đo.

### Tài liệu tham khảo

- [Kho mã nguồn Match-JD-CV tại commit được báo cáo](https://github.com/HauTrungThanh/Match-JD-CV/tree/d350ca3a4cb40bd83214fe92adc490ac27f6a663)
- [API và kiểm soát quyền](https://github.com/HauTrungThanh/Match-JD-CV/blob/d350ca3a4cb40bd83214fe92adc490ac27f6a663/backend/api.mjs)
- [Worker xử lý CV PDF](https://github.com/HauTrungThanh/Match-JD-CV/blob/d350ca3a4cb40bd83214fe92adc490ac27f6a663/backend/review-worker.mjs)
- [AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Lambda pricing](https://aws.amazon.com/lambda/pricing/)
- [DynamoDB pricing](https://aws.amazon.com/dynamodb/pricing/on-demand/)
- [S3 pricing](https://aws.amazon.com/s3/pricing/)
- [CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [FCAJ standards](https://hcm-rules.awsfcaj.com/project/standard)
