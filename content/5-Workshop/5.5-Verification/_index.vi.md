---
title: "Kiểm thử, giám sát và chi phí"
date: 2026-11-30T00:00:00+07:00
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### 5.5.1. Cost Estimation Overview

Để hình dung ngân sách duy trì JD Match CV ở quy mô MVP, mình lập kịch bản trên **AWS Pricing Calculator ngày 30/11/2026**: region **Asia Pacific (Singapore), ap-southeast-1**, **On-Demand**, tiền tệ **USD**, không trừ Free Tier hoặc credit. Region khớp stack `jd-match-cv-demo`. Đây là dự toán theo giả định, được trình bày riêng với lượng sử dụng và chi phí AWS đã ghi nhận.

| Phạm vi | Thành phần |
|---|---|
| Đã triển khai, đưa vào dự toán | Hai Lambda và Function URL; DynamoDB với hai GSI và Streams; S3 CV/logo và artifact; SQS nhận lỗi; CloudWatch logs và ba alarm |
| Quản trị hiện có | SAM/CloudFormation, hai IAM role riêng, Budget account-wide 5 USD/tháng |
| Chưa hoàn tất trên cloud | Document worker tổng quát và thay đổi index/phân trang mới; không cộng thêm tài nguyên cho phần này |
| Future improvements | CloudFront, OCR/NLP và semantic matching, ngoài tổng dự toán |

Không có EC2, API Gateway, VPC, NAT Gateway, load balancer, public IPv4 cấp riêng hoặc Route 53 trong topology đang tính. Matching dùng từ khóa/rubric; không thêm chi phí AI/ML. [Source và template](https://github.com/HauTrungThanh/JD-Match-Cv/tree/2390f6897a3f830c53497370ea0a9df41a280e0e) là nguồn đối chiếu; W62 ghi code AWS `5f3bf15`, chưa gồm mọi thay đổi UI local mới hơn.

### 5.5.2. Usage Assumptions

Các giá trị là **Planning Assumptions**, chưa phải số đo production hoặc thử tải.

| Thông số | Giả định mỗi tháng | Cơ sở / giới hạn |
|---|---|---|
| Người dùng / JD | 500 người hoạt động; 54 tin | MVP và catalogue demo; không phải 500 người đồng thời |
| CV upload | 1.000 PDF, khoảng 2 MB/file | Khoảng hai phiên bản/người; upload thư viện chưa đồng nghĩa ứng tuyển |
| Đơn PDF / worker | 900 đơn; 1.000 invocations tổng | 100 invocations dự phòng retry/trigger lặp |
| Frontend + API Lambda | 100.000 requests, billed duration trung bình 200 ms | Gồm assets/API; chưa đo duration cho tải này |
| Review Lambda | Billed duration trung bình 2.000 ms | Giả định PDF nhỏ, không đảm bảo mọi file xong trong 2 giây |
| Hai Lambda | x86_64, 512 MB, ephemeral 512 MB, buffered | Không Provisioned Concurrency hoặc SnapStart |
| DynamoDB + hai GSI | Tổng 500.000 RRU, 100.000 WRU, storage 1 GB | Đơn vị tính phí đã gồm index/transaction, không phải số API calls |
| S3 Standard | Trung bình 2 GB CV/logo + 0,1 GB artifact; 5.000 write/list; 10.000 read/other | Gồm hoạt động hỗ trợ trong ngân sách request |
| CloudWatch | 0,5 GB ingest; 1 GB query scan; 10.000 GetMetricData metrics; 1.000 other API calls; 3 alarm metrics | Ngân sách giám sát nhỏ, không thêm Lambda Insights/RUM |
| SQS Standard | 30 request units | 10 gửi + 10 nhận + 10 xóa; payload ≤64 KB; không poll rỗng |
| Internet outbound | 5 GB tổng từ Function URL | Response/ảnh/CV qua backend, không cộng lại cùng byte ở S3 |

**Quy đổi DynamoDB:** trong Calculator, item 1 KB, 1 triệu eventual reads và 0,1 triệu standard writes biểu diễn 500.000 RRU/100.000 WRU. Đây là quy đổi đơn vị; code vẫn có strongly consistent reads và transactions. Storage 1 GB đã gồm GSI, không nhân ba. Lambda-trigger không tính phí DynamoDB Streams GetRecords theo pricing; không thêm paid stream reads cho cùng trigger.

**Retention:** AWS giữ log 7 ngày, còn form CloudWatch Calculator giả định một tháng sau nén 15%, tương ứng 0,075 GB-month. Đây là dự phòng archive trong công cụ, không phải cấu hình đã deploy. S3 là dung lượng trung bình tháng; CV chưa có lifecycle tự xóa. Nếu giữ thêm CV mỗi tháng, phải tính lại phần tích lũy.

### 5.5.3. AWS Service Cost Breakdown

| AWS Service | Cấu hình | Mức dùng giả định | Monthly Cost (USD) | Mục đích |
|---|---|---|---:|---|
| Lambda API | 512 MB, x86_64 | 100.000 × 200 ms | 0.19 | Web/API |
| Lambda review | 512 MB, x86_64 | 1.000 × 2.000 ms | 0.02 | Đối chiếu CV |
| DynamoDB | Standard on-demand, table + 2 GSI | 500.000 RRU; 100.000 WRU; 1 GB | 0.42 | Metadata/workflow |
| S3 | Standard, hai bucket private | 2,1 GB; 5.000 write/list; 10.000 read/other | 0.08 | CV/logo và artifact |
| CloudWatch | Standard logs, APIs, query, 3 alarm metrics | Theo bảng giả định | 0.77 | Giám sát |
| SQS | Standard failure destination | 30 request units | 0.00 | Giữ thông tin lỗi |
| Data Transfer | Singapore → Internet | 5 GB, chưa trừ allowance | 0.60 | Response qua Function URL |
| **Total** | | | **2.08** | |

Các dòng khớp [Calculator đã lưu](https://calculator.aws/#/estimate?id=29d1ac87c73803a97c602642ba601f9f97988ba8), giá ngày **30/11/2026**. SAM/IAM không có phí riêng cho cách dùng này; CloudFormation quản lý tài nguyên AWS không thêm phí máy chủ cố định. Function URL không có dòng phí API Gateway.

Công thức Lambda: requests × đơn giá request + requests × billed seconds × memory GB × đơn giá GB-s. API: `100000 × 0.0000002 + 100000 × 0.2 × 0.5 × 0.0000166667 ≈ 0.186667 USD`, hiển thị **0.19 USD**. Transfer: `5 × 0.12 = 0.60 USD`. SQS: `30 × 0.0000004 = 0.000012 USD`, làm tròn **0.00 USD**, không phải vận hành miễn phí.

Calculator làm tròn ở nhiều cấp; công thức chưa làm tròn có thể lệch số hiển thị vài phần nhỏ của cent. Giữ nguyên export AWS. [Inputs, công thức và giới hạn chi tiết](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/COST_ESTIMATION_2026-11-30.md) ghi cách quy đổi đơn vị và đối chiếu giá.

### 5.5.4. Total Estimated Cost

| Khoản | USD |
|---|---:|
| Upfront Cost | **0.00** |
| Estimated Monthly Cost | **2.08** |
| Estimated 12-Month Cost | **24.96** |

Dự phóng 12 tháng giữ nguyên tải và dung lượng trung bình, không dự báo tăng trưởng CV/người dùng. Dùng tổng annual cấp estimate, không cộng lại annual riêng từng dòng đã làm tròn khác cấp: CloudWatch export là 9.23 USD, trong khi 0.77 × 12 là 9.24 USD.

**Chưa gồm:** thuế, Support trả phí, domain/email bên thứ ba, tài nguyên dùng chung; build/redeploy/request vượt giả định; Cost Explorer API và S3 optional request metrics; backup/PITR hiện chưa bật; retry, init, scan hoặc storage vượt ngân sách. Ba alarm chưa có AlarmActions nên không ghi SNS/email là dịch vụ đã triển khai. Chi phí thực tế tùy lượng dùng, region, biểu giá và ưu đãi account. Không truy vấn Billing mới trong lần sửa báo cáo này.

#### Chi phí AWS ghi nhận

Đối chiếu trực tiếp AWS Cost Explorer ngày **30/11/2026**. Truy vấn từ 29/11 đến trước 01/12/2026 theo UTC, lọc region **ap-southeast-1**; dữ liệu trả về hiện có ngày **29/11/2026**, tương ứng từ 07:00 ngày 29/11 đến 07:00 ngày 30/11 theo giờ Việt Nam. AWS vẫn đánh dấu **Estimated**; số liệu ngày 30/11 chưa xuất hiện trong lần truy vấn này.

**Cách tự kiểm tra trên Console:**

1. Mở **Billing and Cost Management → Cost Explorer → Cost and usage**. Chọn kỳ cần xem; chờ dữ liệu cho kỳ đó xuất hiện trước khi chốt báo cáo.
2. Chọn metric **Unblended costs**, khoảng ngày tùy chỉnh, và **Group by: Service**. Lọc **Region: Asia Pacific (Singapore)** nếu cần giới hạn `ap-southeast-1`; xác nhận chế độ ngày/UTC đang hiển thị.
3. Xuất bảng nếu cần lưu bằng chứng. Ghi ngày giờ truy xuất, khoảng dữ liệu thực sự có mặt, trạng thái **Estimated/Final**, đơn vị và độ chính xác hiển thị. Không gọi số Estimated là hóa đơn đã chốt.
4. Đổi **Group by** sang **Charge type** để rà Credits, Refunds và các khoản điều chỉnh; ghi nhận riêng chúng. So sánh tổng chi phí, credit/refund và payable trong Bills khi kỳ đã đóng. Không suy ra net payable từ bảng unblended theo dịch vụ.
5. Stack có tag `Project=JDMatchCv`, nhưng nhóm project chưa được phân bổ trong snapshot; kết quả theo region vì thế là cấp tài khoản, không phải chi phí riêng đã quy cho ứng dụng. Không cộng khoản tài khoản vào dự án nếu chưa tách được.

Lần trích xuất hiện có không lưu breakdown Credits/Refunds hay xác nhận Net payable cuối kỳ. Hai số liệu đó **chưa được nghiệm thu**; kiểm tra riêng qua **Bills → Charges by service / Payments** sau khi AWS chốt kỳ.

| Dịch vụ | Loại sử dụng AWS ghi nhận tại Singapore | Unblended cost (USD) |
|---|---|---:|
| AWS Lambda | 242 requests; 17,023 GB-s | 0,00 |
| Amazon DynamoDB | 838 read request units; 719 write request units; 1 Streams request | 0,00 |
| Amazon S3 | 31 Tier 1 requests; 189 Tier 2 requests | 0,00 |
| Amazon SQS | 17 requests | 0,00 |
| Amazon CloudWatch | Có dữ liệu sử dụng alarm và log ingestion | 0,00 |
| AWS CloudFormation | 42 resource operations | 0,00 |

Mức 0,00 USD là số AWS đang ghi nhận ở độ chính xác hai chữ số thập phân, chưa phải hóa đơn chốt hoặc chi phí vận hành trước ưu đãi. Stack đã gắn tag Project=JDMatchCv, nhưng Cost Explorer trả nhóm Project chưa phân bổ; vì vậy bảng trên phản ánh tài khoản tại Singapore, chưa tách riêng từng tài nguyên của dự án. Lượng sử dụng DynamoDB chưa tách table và GSI; nhóm request S3 cũng chưa tách từng bucket. Dữ liệu có thể thay đổi khi AWS cập nhật, áp dụng ưu đãi hoặc điều chỉnh làm tròn.

Lần lấy dữ liệu trước đó dùng **ba truy vấn Cost Explorer**. API có thể tính 0,01 USD mỗi trang yêu cầu, tương ứng khoảng **0,03 USD** cho ba phản hồi một trang; đây là phí truy vấn dự kiến, chưa xuất hiện trong snapshot. Lần bổ sung dự toán này tái sử dụng snapshot, không truy vấn Billing mới.

#### Đối chiếu lượng sử dụng với chi phí tính theo đơn giá

Mẫu kiểm tra triển khai có 16 request được ghép với đúng 16 dòng Lambda REPORT. Tổng thời gian tính phí 1,245 giây ở 512 MB tương ứng **0,6225 GB-s**. Theo đơn giá Lambda x86_64 tại Singapore đã lưu trong biên bản:

- Compute: 0,6225 × 0,0000166667 ≈ 0,000010375 USD.
- Requests: 16 × 0,0000002 = 0,0000032 USD.
- Tổng riêng Lambda của mẫu: **khoảng 0,000013575 USD trước ưu đãi**.

Đây là phép tính cho mẫu kiểm tra, không phải dòng phí trong hóa đơn. Không cộng lặp mẫu này vào 242 requests của Cost Explorer. Phép tính không gồm DynamoDB/GSI, S3, CloudWatch, SQS, truyền dữ liệu hoặc các request khác. Mẫu nhỏ này không được dùng làm thời gian bình quân tháng; kịch bản tháng dùng các giả định riêng tại mục 5.5.2.

#### Kết quả kiểm thử

| Hạng mục | Kết quả ghi nhận ngày 30/11/2026 |
|---|---|
| Local: lint, TypeScript, test và build | Đạt; 77 tests thành công, CI trên GitHub thành công. |
| Triển khai AWS | Stack jd-match-cv-demo ở trạng thái UPDATE_COMPLETE; hai gói Lambda khớp hash triển khai. |
| Kiểm tra API công khai và quyền khách | 16/16 checks đạt: trang web, assets, danh sách/chi tiết việc làm, ngày đăng/hạn nộp, dữ liệu công khai và chặn API riêng tư. |
| Lambda của mẫu kiểm tra | 16 REPORT; tổng billed duration 1.245 ms, cấu hình 512 MB; Max Memory Used lớn nhất 133 MB. |

Website: [JD Match CV](https://rzknkxhn4fzh7jyinbmeckhtba0mwxmp.lambda-url.ap-southeast-1.on.aws/). Đợt kiểm tra AWS trên chỉ dùng request đọc. Luồng có đăng nhập và worker xử lý CV chưa được kiểm thử end-to-end trong đợt này; chưa có kết quả thử tải 500 hoặc 10.000 người đồng thời. Giao diện hồ sơ và sáng/tối ở bản local mới hơn phiên bản AWS.

### 5.5.5. AWS Pricing Calculator Reference

- [Public Share Link — JD Match CV, Singapore MVP](https://calculator.aws/#/estimate?id=29d1ac87c73803a97c602642ba601f9f97988ba8), đã mở lại bản lưu với ngày giá 30/11/2026; Calculator thông báo thời hạn link một năm.
- [CSV xuất trực tiếp từ AWS Pricing Calculator](../../../images/jd-match-cv/cost/2026-11-30-calculator-export.csv), lưu nguyên file tải về ngày 30/11/2026.
- [JSON tải thật qua Calculator Export](../../../images/jd-match-cv/cost/2026-11-30-calculator-export.json), giữ nguyên nội dung. JSON rút gọn thiếu một số input, nên cần đối chiếu thêm hồ sơ inputs.
- [Hồ sơ giả định và thông số nhập](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/COST_ESTIMATION_2026-11-30.md).
- [Hướng dẫn từng menu Console và khung ảnh cần chụp](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/AWS_DEPLOY_SCREENSHOT_GUIDE_VI.md).

**Ảnh 5.5-A — My Estimate, chụp thật ngày 30/11/2026.**

![Calculator: JD Match CV, 2.08 USD/tháng và 24.96 USD/12 tháng](../../../images/jd-match-cv/calculator-summary-2026-11-30.jpg)

![Bảng bảy dòng dự toán tại Singapore trên AWS Pricing Calculator](../../../images/jd-match-cv/calculator-services-2026-11-30.jpg)

CSV giữ cả độ chính xác do công cụ xuất, ví dụ DynamoDB là `0.42000000000000004`; bảng hiển thị **0.42 USD** như giao diện. [Phép tính DynamoDB](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-11-30-calculator-ddb.txt) và [CloudWatch](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-11-30-calculator-cloudwatch.txt) được lưu từ nội dung Calculator để đối chiếu. Ảnh inputs từng dịch vụ vẫn chờ bổ sung. Mục 5.4 có ảnh production và HR ngày 30/11; còn thiếu ảnh công cụ/đóng gói ban đầu và ảnh rà change set trước Execute. Ca thứ hai xác minh ứng viên thấy trạng thái và thông báo trong ứng dụng; tải CV gốc của HR lỗi xác thực nên toàn E2E vẫn PARTIAL. Minh chứng Calculator không thay thế bằng chứng ứng dụng chạy.

### 5.5.6. Cost Optimization Strategy

| Trạng thái | Biện pháp | Giới hạn |
|---|---|---|
| Đã có trong template/biên bản | Lambda/DynamoDB on-demand; không duy trì EC2/NAT | Storage/alarm có thể tính phí dù không có truy cập |
| Đã cấu hình | Logs 7 ngày; artifact lifecycle 30 ngày, abort multipart 1 ngày | Giữ bằng chứng/rollback trước expiry; không tự áp lifecycle này lên CV |
| Có trong bản triển khai ghi nhận | Nén ảnh, Brotli, cache assets theo hash | Chưa có phần trăm tiết kiệm được đo cho kịch bản này |
| Đã ghi nhận | Budget 5 USD/tháng, cảnh báo actual 80%/100% | Account-wide, không hard cap |
| Đề xuất sau đo | Cloud E2E giới hạn; so memory/architecture; rà index, access pattern và retention CV | Cần so correctness, billed duration và usage trước/sau |
| Dừng production sau khi chủ dự án duyệt | Theo kế hoạch 5.6: giữ và xác minh dữ liệu cần lưu, ngừng request vào API, rà DeletionPolicy, xử lý riêng stack ứng dụng/artifact, kiểm tra tài nguyên Retain | Report hiện chỉ ghi chú trình tự; chưa dừng dịch vụ hoặc xóa tài nguyên production |

Tắt máy local không dừng tài nguyên AWS. Chưa có số đo tiết kiệm, năng lực phục vụ 500/10.000 người đồng thời hoặc độ chính xác mô hình để đưa ra cam kết.

### Tài liệu tham khảo

- [FCAJ report requirements](https://hcm-rules.awsfcaj.com/project/content)
- [AWS Pricing Calculator documentation](https://docs.aws.amazon.com/pricing-calculator/)
- [Saving and sharing estimates](https://docs.aws.amazon.com/pricing-calculator/latest/userguide/save-share-estimate.html)
- [Export estimates](https://docs.aws.amazon.com/pricing-calculator/latest/userguide/export-estimate.html)
- [Lambda pricing](https://aws.amazon.com/lambda/pricing/)
- [DynamoDB on-demand pricing and Streams](https://aws.amazon.com/dynamodb/pricing/on-demand/)
- [S3 pricing](https://aws.amazon.com/s3/pricing/)
- [CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [SQS pricing](https://aws.amazon.com/sqs/pricing/)
- [Data Transfer pricing](https://aws.amazon.com/ec2/pricing/on-demand/#Data_Transfer)
- [CloudFormation pricing](https://aws.amazon.com/cloudformation/pricing/)
- [AWS Budgets pricing](https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/)
- [Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)
- [W60 service rates, SKUs and lookup dates](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/verification/2026-11-30-w60-prices.json)
- [W60 transfer rates](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/verification/2026-11-30-w60-transfer-prices.json)
- [Dữ liệu Cost Explorer theo dịch vụ và usage type](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-11-30-singapore-service-usage-daily.json)
- [Đối chiếu phân bổ tag Project](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-11-30-singapore-project-tag-cost.json)
- [AWS Cost Explorer: thời gian cập nhật dữ liệu](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- [Cost Explorer GetCostAndUsage API](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html)
- [Kết quả kiểm thử local](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/verification/2026-11-30-r55-check.txt)
- [Biên bản triển khai và Lambda REPORT](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/AWS_ROLLOUT_2026-11-30.md)
- [AWS Lambda pricing](https://aws.amazon.com/lambda/pricing/)
- [AWS Cost Explorer pricing](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/pricing/)
- [Xem CloudWatch logs của Lambda](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs-view.html)
