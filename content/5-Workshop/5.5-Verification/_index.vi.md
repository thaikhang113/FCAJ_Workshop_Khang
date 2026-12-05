---
title: "Nghiệm thu và dự toán chi phí"
date: 2026-11-30T00:00:00+07:00
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### Nghiệm thu bản triển khai của bạn

| Kiểm tra | Kết quả cần thấy |
| --- | --- |
| Local | Trang **http://127.0.0.1:4175/** và danh sách việc làm mẫu mở được. |
| AWS | Hai stack mới đạt **CREATE_COMPLETE**; **FunctionUrl** của stack ứng dụng mở trang chủ và danh sách tin đã nạp. |
| Đơn ứng tuyển | Ứng viên thấy đơn mới; HR mở được đúng hồ sơ và đổi sang **Đang xem xét**; ứng viên thấy mốc mới. |
| Worker | Với PDF thử, xác nhận **completed** hoặc ghi nhận kết quả **manual** trên đúng đơn. Nếu còn **pending**, xem [5.4.8]({{< relref "5-Workshop/5.4-AWS/5.4.8-operations" >}}). |

Ghi lại commit đã clone, region, tên stack lab và kết quả từng bước. Chi phí bên dưới là ví dụ dự toán của nhóm. Workshop bật **EnableAsyncReview=true** như profile dự toán; hóa đơn của lượt thực hành phụ thuộc mức sử dụng thực tế và thời gian giữ lab.

Kiểm tra lại từ bản sao sạch của commit **0dd11ef**: cài dependency, build, đóng gói Lambda và xác thực SAM thành công; trang local trả HTTP 200 và có tin **Frontend Developer Intern — Mạch số Studio**. Đây là kết quả chạy local, chưa phải biên bản tạo stack mới trên AWS.

### Dự toán tham khảo từ các lần đo của nhóm


### 5.5.1. Tổng quan dự toán chi phí

Để người xem dễ hình dung chi phí, em tách số AWS đã ghi nhận khỏi phần dự toán. Mức **2,08 USD/tháng** được nhập vào **AWS Pricing Calculator ngày 30/11/2026**, tại **Asia Pacific (Singapore), `ap-southeast-1`**, theo giá **On-Demand**, đơn vị **USD**; chưa trừ Free Tier, credit hay thuế. Đây là profile có bật review bất đồng bộ, không phải mặc định của template repo mới và cũng không phải hóa đơn.

| Phạm vi | Thành phần |
|---|---|
| Profile async-review trong Calculator | Hai Lambda; DynamoDB On-Demand, hai GSI và Streams; hai bucket S3; SQS nhận lỗi; CloudWatch logs và ba alarm |
| Mặc định trong repo `Match-JD-CV` | `EnableAsyncReview=false`: một API Lambda, DynamoDB On-Demand, bucket CV và log retention 7 ngày; không có worker, SQS hoặc alarm review |
| Lab ở mục 5.4 | Bật review bất đồng bộ khi tạo stack, cùng nhóm tài nguyên với profile dự toán |
| Cải tiến chưa tính | CloudFront, OCR/NLP, đối sánh ngữ nghĩa và worker tài liệu tổng quát |

Template hiện tại không có EC2, API Gateway, VPC, NAT Gateway, load balancer, public IPv4 riêng hoặc Route 53. Đối chiếu bằng từ khóa và rubric, chưa dùng AI/ML. [Mã nguồn và template trong repo dự án](https://github.com/HauTrungThanh/Match-JD-CV/tree/0dd11ef787d884475cca59b8dee3d38e0ce78331) là căn cứ cho cấu hình lab; các phép đo của nhóm bên dưới là dữ liệu tham khảo riêng.

### 5.5.2. Giả định về lượng sử dụng

Các con số dưới đây là giả định để nhập Calculator. Lần thử AWS có 16 request; chưa có thử tải 500 hoặc 1.000 người đồng thời.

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

**Quy đổi DynamoDB:** Calculator dùng item 1 KB, 1 triệu lượt đọc eventual và 0,1 triệu standard writes để biểu diễn 500.000 RRU/100.000 WRU. Đây là cách quy đổi đơn vị tính phí; mã nguồn vẫn có lượt đọc strongly consistent và transaction. 1 GB storage đã gồm hai GSI. Không tính trùng lượt đọc Streams cho Lambda-trigger.

**Retention:** AWS giữ log 7 ngày, còn form CloudWatch Calculator giả định một tháng sau nén 15%, tương ứng 0,075 GB-month. Đây là dự phòng archive trong công cụ, không phải cấu hình đã deploy. S3 là dung lượng trung bình tháng; CV chưa có lifecycle tự xóa. Nếu giữ thêm CV mỗi tháng, phải tính lại phần tích lũy.

### 5.5.3. Chi phí profile async-review theo dịch vụ AWS

Bảng này giữ mức dự toán 2,08 USD/tháng của profile có bật worker review. Template repo mới mặc định tắt tính năng đó; kịch bản mặc định được tính riêng ở mục 5.5.4.

| Dịch vụ AWS | Cấu hình | Lượng dùng giả định | Chi phí/tháng (USD) | Mục đích |
|---|---|---|---:|---|
| Lambda API | 512 MB, x86_64 | 100.000 × 200 ms | 0.19 | Web/API |
| Lambda review | 512 MB, x86_64 | 1.000 × 2.000 ms | 0.02 | Đối chiếu CV |
| DynamoDB | Standard on-demand, table + 2 GSI | 500.000 RRU; 100.000 WRU; 1 GB | 0.42 | Metadata/workflow |
| S3 | Standard, hai bucket private | 2,1 GB; 5.000 write/list; 10.000 read/other | 0.08 | CV/logo và artifact |
| CloudWatch | Standard logs, APIs, query, 3 alarm metrics | Theo bảng giả định | 0.77 | Giám sát |
| SQS | Standard failure destination | 30 request units | 0.00 | Giữ thông tin lỗi |
| Data Transfer | Singapore → Internet | 5 GB, chưa trừ allowance | 0.60 | Response qua Function URL |
| **Total** | | | **2.08** | |

Các dòng khớp [bản dự toán đã lưu trong AWS Pricing Calculator](https://calculator.aws/#/estimate?id=29d1ac87c73803a97c602642ba601f9f97988ba8), tính theo giá ngày **30/11/2026**. SAM, IAM và CloudFormation không thêm máy chủ chạy thường trực trong cấu hình này. Function URL cũng không tạo dòng phí API Gateway.

Công thức Lambda: requests × đơn giá request + requests × billed seconds × memory GB × đơn giá GB-s. API: `100000 × 0.0000002 + 100000 × 0.2 × 0.5 × 0.0000166667 ≈ 0.186667 USD`, hiển thị **0.19 USD**. Transfer: `5 × 0.12 = 0.60 USD`. SQS: `30 × 0.0000004 = 0.000012 USD`, làm tròn **0.00 USD**, không phải vận hành miễn phí.

Calculator làm tròn ở nhiều cấp; công thức chưa làm tròn có thể lệch số hiển thị vài phần nhỏ của cent. Giữ nguyên export AWS. [Inputs, công thức và giới hạn chi tiết](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/COST_ESTIMATION_2026-11-30.md) ghi cách quy đổi đơn vị và đối chiếu giá.

### 5.5.4. Tổng chi phí dự kiến và số liệu Billing

| Khoản | USD |
|---|---:|
| Chi phí ban đầu | **0.00** |
| Chi phí ước tính mỗi tháng | **2.08** |
| Chi phí ước tính 12 tháng | **24.96** |

Dự phóng 12 tháng giữ nguyên tải và dung lượng trung bình, không dự báo tăng trưởng CV/người dùng. Dùng tổng annual cấp estimate, không cộng lại annual riêng từng dòng đã làm tròn khác cấp: CloudWatch export là 9.23 USD, trong khi 0.77 × 12 là 9.24 USD.

**Chưa gồm:** thuế, Support trả phí, domain/email bên thứ ba, tài nguyên dùng chung, build/redeploy, backup/PITR, retry và lượng dùng vượt giả định. Ba alarm chưa có AlarmActions nên không cộng SNS/email. Chi phí thay đổi theo số request, kích thước dữ liệu, region, biểu giá và ưu đãi tài khoản.

#### Chi phí theo lượt truy cập: 1, 500 và 1.000 người

Mỗi người gửi **một yêu cầu chỉ đọc mỗi ngày** trong 30 ngày. Kịch bản 500 và 1.000 người giả định các yêu cầu trong ngày đến cùng lúc. Dự toán dùng giá On-Demand tại Singapore, trước thuế và chưa áp dụng Free Tier hay credit.

| Thành phần | Giả định |
|---|---|
| AWS Lambda | 1 lượt chạy x86_64, 512 MB, tính phí 200 ms |
| Amazon DynamoDB | 1 lần đọc nhất quán mạnh một mục 1 KB |
| Phản hồi và nhật ký | 50 KB dữ liệu trả qua Internet; 5 KB log CloudWatch, lưu 7 ngày |

**Một yêu cầu đọc: 0,00001151442 USD.** Chi phí lưu trữ nền là **0,3375 USD/tháng** cho 1 GB DynamoDB và 2,1 GB S3 Standard.

| Số người mỗi đợt | Yêu cầu/tháng | Phí mỗi đợt (USD) | Phí yêu cầu/tháng (USD) | Tổng/tháng (USD) |
|---:|---:|---:|---:|---:|
| 1 | 30 | 0,00001151442 | 0,0003454326 | **0,34** |
| 500 | 15.000 | 0,00575721 | 0,1727163 | **0,51** |
| 1.000 | 30.000 | 0,01151442 | 0,3454326 | **0,68** |

Tổng tháng = phí yêu cầu của 30 đợt + phí lưu trữ nền, làm tròn đến cent. [Dữ liệu đầu vào và phép tính theo dịch vụ](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-12-01-concurrent-cost-estimates.json).

| Thành phần/tháng | 500 người | 1.000 người |
|---|---:|---:|
| DynamoDB 1 GB + S3 2,1 GB | 0,3375 USD | 0,3375 USD |
| Lambda API | 0,0280 USD | 0,0560 USD |
| DynamoDB read | 0,0021 USD | 0,0043 USD |
| Internet transfer | 0,0900 USD | 0,1800 USD |
| CloudWatch logs, gồm lưu 7 ngày | 0,0526 USD | 0,1052 USD |
| **Tổng dự kiến** | **0,51 USD** | **0,68 USD** |

Đây là workload riêng, **không cộng** với profile async-review 2,08 USD/tháng. Hai con số dùng lượng request và tài nguyên khác nhau. Kịch bản mặc định không có upload CV, S3 requests, worker, SQS hay alarms. Nếu một lượt vào trang phát sinh thêm API/asset request hoặc nộp hồ sơ, phải tính lại.

Con số đồng thời mô tả một đợt request, không chứng minh website chịu được tải đó. Chưa có kiểm thử tải AWS cho 500/1.000 người; độ trễ, giới hạn đồng thời Lambda, partition DynamoDB và số request thực tế có thể làm thay đổi trải nghiệm lẫn chi phí.

#### Lý do chọn nhóm dịch vụ

Template repo mới dùng Lambda Function URL và DynamoDB On-Demand: tính theo lượt chạy, request unit và dung lượng, không dành sẵn compute/read-write capacity cho giờ ít truy cập. Function URL không thêm dòng API Gateway. Đây là lý do phù hợp với MVP có tải chưa ổn định, **không phải bằng chứng luôn rẻ hơn EC2 hay provisioned capacity**. Chưa có dự toán đối chứng nên không khẳng định khoản hoặc tỷ lệ tiết kiệm.

#### Chi phí tài khoản đã ghi nhận

Ảnh thẻ tổng quan Billing chụp ngày **01/12/2026** hiển thị chi phí từ đầu tháng **0,00 USD** và thẻ “last month's total cost” là **0,03 USD**. Khi kiểm tra trực tiếp trang **Bills** lúc **16:53 GMT+7**, kỳ tháng 11 có trạng thái **Pending**, tổng ước tính **0,00 USD**; AWS thông báo credit của Free Plan chi trả chi phí trong gói. Trên cùng trang Bills, thẻ riêng “Highest AWS Region spend” hiển thị **0,03 USD** tại **US East (N. Virginia)**. Đây là các góc nhìn cấp tài khoản khác nhau; hóa đơn tháng 11 chưa chốt và chưa có số nào được phân bổ riêng cho JD Match CV.

![Tóm tắt Billing đã cắt vùng nhạy cảm: (1) tháng hiện tại, (2) tổng tháng trước](../../../images/jd-match-cv/cost/billing-cost-summary-cropped-annotated-2026-12-01.png)

**Đọc ảnh:** (1) **Month-to-date cost: 0,00 USD**; (2) thẻ tổng tháng trước của dashboard: **0,03 USD**. Khung viền rỗng đánh dấu hai giá trị. Trang Bills kiểm tra sau đó hiển thị ước tính tháng 11 là 0,00 USD và trạng thái Pending; không xem thẻ dashboard là khoản phải trả đã chốt. Tên tài khoản, số tài khoản và danh tính đăng nhập không nằm trong ảnh.

Snapshot AWS Cost Explorer lưu ngày **30/11/2026** truy vấn từ 29/11 đến trước 01/12 theo UTC, lọc region **ap-southeast-1**. Phản hồi có dữ liệu ngày **29/11/2026** (07:00 ngày 29/11 đến 07:00 ngày 30/11 giờ Việt Nam), được AWS đánh dấu **Estimated**; chưa phải kỳ đã chốt. Ảnh Billing và snapshot Cost Explorer đều ở phạm vi tài khoản, không chứng minh chi phí riêng của ứng dụng.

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

Mức 0,00 USD của Cost Explorer là số hiển thị đến hai chữ số thập phân, chưa phải hóa đơn chốt hoặc chi phí trước credit. AWS Bills hiển thị kỳ tháng 11 Pending với tổng ước tính 0,00 USD và thông báo credit của Free Plan chi trả chi phí hợp lệ. Stack có tag `Project=JDMatchCv`, nhưng nhóm Project trong snapshot Cost Explorer vẫn chưa phân bổ. Bảng dưới phản ánh lượng dùng ở tài khoản Singapore; chưa tách được table/GSI hay từng bucket S3. AWS có thể cập nhật số liệu sau đó.

Lần lấy dữ liệu trước đó dùng **ba truy vấn Cost Explorer**. API có thể tính 0,01 USD mỗi trang yêu cầu, tương ứng khoảng **0,03 USD** cho ba phản hồi một trang; đây là phí truy vấn dự kiến, chưa xuất hiện trong snapshot.

#### Đối chiếu lượng sử dụng với chi phí tính theo đơn giá

Mẫu kiểm tra triển khai có 16 request được ghép với đúng 16 dòng Lambda REPORT. Tổng thời gian tính phí 1,245 giây ở 512 MB tương ứng **0,6225 GB-s**. Theo đơn giá Lambda x86_64 tại Singapore đã lưu trong biên bản:

- Compute: 0,6225 × 0,0000166667 ≈ 0,000010375 USD.
- Requests: 16 × 0,0000002 = 0,0000032 USD.
- Tổng riêng Lambda của mẫu: **khoảng 0,000013575 USD trước ưu đãi**.

Đây là phép tính cho mẫu kiểm tra, không phải dòng phí trong hóa đơn. Không cộng lặp mẫu này vào 242 requests của Cost Explorer. Phép tính không gồm DynamoDB/GSI, S3, CloudWatch, SQS, truyền dữ liệu hoặc các request khác. Mẫu nhỏ này không được dùng làm thời gian bình quân tháng; kịch bản tháng dùng các giả định riêng tại mục 5.5.2.

#### Kết quả kiểm thử

| Hạng mục | Ngày ghi nhận | Kết quả |
|---|---|---|
| Kiểm tra local: lint, TypeScript, test và build | 01/12/2026 | Đạt trên nhánh `feat/auth-profile-docs`, revision `f606681`; 78 tests thành công. Lần kiểm tra này không chạy GitHub CI. |
| Triển khai AWS | 30/11/2026 | Stack jd-match-cv-demo ở trạng thái UPDATE_COMPLETE; hai gói Lambda khớp hash triển khai. |
| Kiểm tra API công khai và quyền khách | 30/11/2026 | 16/16 checks đạt: trang web, assets, danh sách/chi tiết việc làm, ngày đăng/hạn nộp, dữ liệu công khai và chặn API riêng tư. |
| Lambda của mẫu kiểm tra | 30/11/2026 | 16 REPORT; tổng billed duration 1.245 ms, cấu hình 512 MB; Max Memory Used lớn nhất 133 MB. |

Website: [JD Match CV](https://rzknkxhn4fzh7jyinbmeckhtba0mwxmp.lambda-url.ap-southeast-1.on.aws/). Đợt kiểm tra AWS trên chỉ dùng request đọc. Luồng có đăng nhập và worker xử lý CV chưa được kiểm thử end-to-end trong đợt này; chưa có kết quả thử tải 500 hoặc 10.000 người đồng thời. Giao diện hồ sơ và sáng/tối ở bản local mới hơn phiên bản AWS.

Kết quả cũ thuộc riêng revision **f606681**. Xem [biên bản ngày 01/12/2026](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-12-01-local-check-record.txt) để biết lệnh và phạm vi.

![Tóm tắt lint, TypeScript, 78 tests đạt, build và kiểm tra một số mẫu rủi ro trên feat/auth-profile-docs tại f606681](../../images/jd-match-cv/workshop/5-4-2-a-local-checks-2026-12-01.svg)

![Tóm tắt nội dung gói Lambda và SAM template validation thành công; kiểm tra gói không có nghĩa là đã deploy](../../images/jd-match-cv/workshop/5-4-2-b-package-sam-2026-12-01.svg)

### 5.5.5. Căn cứ từ AWS Pricing Calculator

- [Public Share Link — JD Match CV, Singapore MVP](https://calculator.aws/#/estimate?id=29d1ac87c73803a97c602642ba601f9f97988ba8), đã mở lại bản lưu với ngày giá 30/11/2026; Calculator thông báo thời hạn link một năm.
- [CSV xuất trực tiếp từ AWS Pricing Calculator](../../../images/jd-match-cv/cost/2026-11-30-calculator-export.csv), lưu nguyên file tải về ngày 30/11/2026.
- [JSON tải thật qua Calculator Export](../../../images/jd-match-cv/cost/2026-11-30-calculator-export.json), giữ nguyên nội dung. JSON rút gọn thiếu một số input, nên cần đối chiếu thêm hồ sơ inputs.
- [Hồ sơ giả định dự toán MVP](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/COST_ESTIMATION_2026-11-30.md).
- [Tính toán 500/1.000 người đồng thời](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/COST_ESTIMATION_2026-12-01.md) và [kết quả chi tiết dạng JSON](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-12-01-concurrent-cost-estimates.json).
- [Hướng dẫn từng menu Console và khung ảnh cần chụp](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/AWS_DEPLOY_SCREENSHOT_GUIDE_VI.md).

**Ảnh 5.5-A — Tổng dự toán trong AWS Pricing Calculator, chụp ngày 30/11/2026.**

![Tổng dự toán: (1) 2,08 USD/tháng, (2) 24,96 USD/12 tháng](../../../images/jd-match-cv/cost/calculator-summary-cropped-annotated-2026-11-30.png)

**Ảnh 5.5-B — Cột chi phí/tháng của bảy dịch vụ tại Singapore.**

![AWS Pricing Calculator: (3) chi phí từng dịch vụ mỗi tháng](../../../images/jd-match-cv/cost/calculator-services-cropped-annotated-2026-11-30.png)

CSV giữ nguyên độ chính xác do Calculator xuất, ví dụ DynamoDB là `0.42000000000000004`; báo cáo trình bày **0,42 USD** như trên giao diện. Các input và công thức đầy đủ nằm trong hồ sơ dự toán và JSON kịch bản, để người đọc có thể kiểm tra lại. Ảnh bảng dịch vụ chỉ làm rõ cột tổng theo tháng; nó không thay thế bằng chứng ứng dụng đang chạy. Ca thứ hai xác minh ứng viên thấy trạng thái và thông báo trong ứng dụng; tải CV gốc của HR gặp lỗi xác thực nên toàn E2E vẫn PARTIAL.

### 5.5.6. Lựa chọn công nghệ và kiểm soát chi phí

| Trạng thái | Biện pháp | Giới hạn |
|---|---|---|
| Đã có trong template/biên bản | Lambda và DynamoDB On-Demand; topology không có EC2/NAT | Tránh dành sẵn compute/throughput cho giờ ít tải; storage và alarm vẫn có thể tính phí |
| Đã cấu hình | Logs 7 ngày; artifact lifecycle 30 ngày, abort multipart 1 ngày | Giữ bằng chứng/rollback trước expiry; không tự áp lifecycle này lên CV |
| Có trong bản triển khai ghi nhận | Nén ảnh, Brotli, cache assets theo hash | Chưa có phần trăm tiết kiệm được đo cho kịch bản này |
| Đã ghi nhận | Budget 5 USD/tháng, cảnh báo actual 80%/100% | Account-wide, không hard cap |
| Đề xuất sau đo | Cloud E2E giới hạn; so memory/architecture; rà index, access pattern và retention CV | Cần so correctness, billed duration và usage trước/sau |

Tắt máy local không dừng tài nguyên AWS. Kịch bản 500/1.000 người là phép tính một request/người/ngày; chưa có số đo tiết kiệm so với EC2/provisioned capacity hoặc kiểm thử tải để cam kết năng lực phục vụ.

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
- [Đơn giá dịch vụ Singapore trong repo dự án Match-JD-CV](https://github.com/HauTrungThanh/Match-JD-CV/blob/f606681038f11bb664a09c220502237c5a6f8c50/scripts/measurement/prices-snapshot.json)
- [Dữ liệu Cost Explorer theo dịch vụ và usage type](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-11-30-singapore-service-usage-daily.json)
- [Đối chiếu phân bổ tag Project](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-11-30-singapore-project-tag-cost.json)
- [AWS Cost Explorer: thời gian cập nhật dữ liệu](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- [Cost Explorer GetCostAndUsage API](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html)
- [Biên bản kiểm tra local trên nhánh `feat/auth-profile-docs`](https://github.com/HauTrungThanh/fcj-internship-report/blob/main/docs/verification/2026-12-01-local-check-record.txt)
- [Biên bản triển khai và Lambda REPORT](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/AWS_ROLLOUT_2026-11-30.md)
- [AWS Lambda pricing](https://aws.amazon.com/lambda/pricing/)
- [AWS Cost Explorer pricing](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/pricing/)
- [Xem CloudWatch logs của Lambda](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs-view.html)
