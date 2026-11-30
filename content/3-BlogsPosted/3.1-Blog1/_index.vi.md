---
title: "Blog 1"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# XỬ LÝ BÀI TOÁN FLASH SALE TRÊN AWS: TẠI SAO CÀNG DÙNG LAMBDA THÌ DATABASE CÀNG DỄ SẬP, VÀ CÁCH "XẾP HÀNG" BẰNG SQS FIFO + STEP FUNCTIONS

> **Tác giả:** Đỗ Anh Kiệt  
> **Ngày đăng:** 28/11/2026  
> **Bài viết gốc trên AWS Study Group:** [Xem bài đăng trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2352575125507446/)

Chào mọi người, gần đây mình có làm một dự án nhỏ mô phỏng hệ thống đặt vé sự kiện / săn voucher giờ cao điểm trên AWS. Lúc test một mình hay chạy thử với vài chục người thì hệ thống mượt như mơ. Nhưng vừa giả lập vài trăm người bấm **"Đặt vé"** cùng một lúc, một chuyện khá ngược đời xảy ra: **AWS Lambda vẫn chạy phà phà, còn con Database phía sau (Amazon RDS PostgreSQL) thì lăn ra "ngất xỉu" với lỗi `Too many connections`.**

Ngồi tìm hiểu lại cách hoạt động của các dịch vụ AWS, mình mới ngộ ra lý do và thiết kế lại toàn bộ luồng xử lý. Nay viết lại thật dễ hiểu để chia sẻ cho anh em nào đang làm đồ án hoặc mới tiếp cận Serverless đỡ vấp phải vết xe đổ giống mình.

---

### 1. Tại sao hệ thống ban đầu lại sập?

Ban đầu mình làm theo cách cơ bản nhất ai cũng hay dùng:

`Người dùng -> API Gateway -> AWS Lambda -> RDS PostgreSQL`

Hãy tưởng tượng hệ thống này giống như một quán trà sữa mở chương trình giảm giá lúc 12h trưa:
* **AWS Lambda** giống như một đội nhân viên nhận đơn siêu đông, khách đông tới đâu nhân viên tự "nhân bản" ra tới đó.
* **RDS PostgreSQL (`db.t4g.micro`)** giống như một anh pha chế duy nhất đứng trong quầy, cùng một lúc chỉ nghe được tối đa khoảng 80–100 người gọi món.

Khi 500 khách cùng ùa vào lúc 12h trưa, **3 thảm họa** lập tức xảy ra:

* **Vấn đề 1 — Quá tải kết nối (Connection Storm):** 500 khách vào, Lambda tự nhân bản ra hàng trăm nhân viên, rồi cả trăm người này cùng lúc chạy vào quầy gọi anh pha chế (mở hàng trăm kết nối vào RDS). Anh pha chế bị ngợp vì quá giới hạn chịu đựng, đơ luôn không làm được gì nữa, và khách hàng nhận ngay lỗi `500`.
* **Vấn đề 2 — Bán lố vé (Overselling):** Giả sử quán chỉ còn đúng 1 suất khuyến mãi cuối cùng. Hai nhân viên Lambda cùng chạy vào xem bảng tồn kho (`SELECT`), cả hai đều thấy còn 1, thế là cả hai cùng quay ra chốt đơn cho 2 khách khác nhau (`UPDATE`). Kết quả: quán chỉ có 1 vé nhưng lại bán ra thành 2 vé (tồn kho bị âm).
* **Vấn đề 3 — Lỗi dở dang giữa chừng:** Quy trình mua vé có 3 bước: **(1) Giữ vé -> (2) Ghi hóa đơn vào Database -> (3) Trừ tiền thanh toán**. Nếu bước 1 và 2 đã xong nhưng bước 3 bị lỗi mạng hoặc thẻ hết tiền, làm sao tự động cộng trả lại cái vé vừa giữ? Nếu chỉ tự viết `try/catch` trong code, lỡ lúc đó hàm Lambda bị tắt đột ngột (timeout) thì cái vé đó sẽ bị "treo" mất tích luôn.

---

### 2. Cách mình thiết kế lại trên AWS: Cho khách xếp hàng trật tự

Thay vì để cả nghìn người ùa thẳng vào quầy, mình chuyển sang cơ chế xếp hàng xử lý lần lượt:

`Người dùng -> API Gateway (đẩy thẳng vào hàng đợi) -> SQS FIFO -> Lambda Worker (tối đa 10 luồng) -> Step Functions (DynamoDB -> RDS -> Thanh toán)`

![Kiến trúc xử lý Flash Sale trên AWS với SQS FIFO và Step Functions](/images/3-BlogsPosted/blog1-flashsale-architecture.jpg)

Mỗi thành phần trong sơ đồ giải quyết đúng 1 nỗi đau ở trên:

#### Bước 1: Mở quầy phát số thứ tự bằng SQS + giới hạn 10 nhân viên Lambda (Tiết kiệm tiền hơn RDS Proxy)
* Bình thường, AWS có dịch vụ **Amazon RDS Proxy** đứng giữa để gom kết nối cho đỡ quá tải Database. Nhưng RDS Proxy tính phí cố định theo giờ chạy, với đồ án sinh viên chạy 24/7 thì hơi "xót ví".
* Cách rẻ hơn rất nhiều: đặt một hàng đợi **Amazon SQS** làm nơi xếp hàng. Mình nối thẳng **API Gateway vào SQS** (Direct Integration, không cần qua Lambda trung gian). Khi khách bấm "Đặt vé", hệ thống nhận yêu cầu bỏ vào hàng đợi rồi báo ngay cho khách *"Đã tiếp nhận yêu cầu, bạn chờ chút nhé"* (mã `202 Accepted`).
* Ở đầu ra của hàng đợi, mình cài thông số `MaximumConcurrency = 10` cho **Lambda Worker**. Nghĩa là dù ngoài kia có 10.000 người bấm mua cùng lúc, cùng một thời điểm cũng chỉ có tối đa 10 nhân viên Lambda bước vào làm việc với RDS. Anh pha chế RDS từ đó sống khỏe, không bao giờ còn lỗi quá tải kết nối.

#### Bước 2: Chặn khách "bấm điên cuồng" bằng SQS FIFO và trừ vé an toàn trên DynamoDB
* Khi web hơi lag, người dùng hay có thói quen bấm nút "Mua ngay" 5 lần liên tiếp. Để không bị tạo 5 đơn trùng nhau, mình dùng **SQS FIFO** và gắn mã chống trùng lặp (`MessageDeduplicationId = user_id + "_" + event_id`). Trong vòng 5 phút, nếu cùng một người bấm nhiều lần, hàng đợi tự động gạt bỏ các lần bấm dư ngay từ cửa.
* **Mẹo nhỏ tránh tự bóp băng thông:** Khi cấu hình SQS FIFO có một mục tên là `MessageGroupId` (gom nhóm xếp hàng). **Đừng đặt `MessageGroupId = event_id`**, vì làm vậy cả 1.000 người mua vé của cùng 1 sự kiện sẽ bị ép xếp chung 1 hàng dọc, mỗi lần chỉ xử lý được đúng 1 người (làm phí mất 10 luồng Lambda). Hãy đặt **`MessageGroupId = user_id`** — như vậy các thao tác của cùng 1 người vẫn giữ đúng thứ tự, còn 10 người khác nhau vẫn được 10 Lambda xử lý song song cực nhanh.
* Còn để không bao giờ bị bán lố vé, mình không đếm vé trên RDS mà đưa con số tồn kho (`remaining_tickets`) sang **Amazon DynamoDB**. Thay vì đọc rồi mới trừ, mình dùng 1 lệnh duy nhất vừa kiểm tra vừa trừ (`UpdateItem` kèm `ConditionExpression: "remaining_tickets >= :qty"`). DynamoDB tự khóa ở tầng lưu trữ: nếu vé đã về 0, người đến sau bị từ chối ngay lập tức, không bao giờ có chuyện âm kho.

#### Bước 3: Thuê "người quản lý quy trình" AWS Step Functions để tự động hoàn tác khi lỗi
* Với luồng 3 bước có liên quan đến tiền bạc: **(1) Trừ vé trên DynamoDB -> (2) Lưu đơn vào RDS -> (3) Thanh toán**, mình dùng **AWS Step Functions (Standard Workflow)**. Mình chọn loại **Standard** (chứ không chọn Express) vì Standard đảm bảo mỗi đơn hàng chạy đúng 1 lần duy nhất (*Exactly-once*), không lo khách bị trừ tiền 2 lần, lại có giao diện xem lại lịch sử cực dễ.
* Cái hay nhất của Step Functions là tính năng tự động hoàn tác (**Saga Pattern**): ở mỗi bước mình chỉ cần cài nhánh `Catch` (bắt lỗi). Nếu bước Thanh toán bị lỗi, Step Functions tự động chạy ngược lại quy trình: **Hủy đơn trong RDS -> Cộng trả lại 1 vé vào DynamoDB -> Nhắn báo lỗi cho khách (qua SNS)**. Mọi đường đi nước bước đều hiện thành sơ đồ màu xanh/đỏ rõ ràng trên màn hình AWS, tìm lỗi nhanh hơn rất nhiều so với ngồi mò từng dòng log.

---

### 3. Ba lưu ý nhỏ khi áp dụng vào đồ án thật

1. **Đừng bao giờ cho lưu lượng người dùng chạm thẳng vào RDS:** Lambda mở rộng trong chớp mắt, còn RDS thì có giới hạn cố định. Luôn cần một hàng đợi (SQS) hoặc giới hạn `MaximumConcurrency` ở giữa làm "van điều áp".
2. **Cài đặt thời gian chờ (`Visibility Timeout`) và giỏ rác (`DLQ`) cho SQS:** Nếu hàm Lambda của bạn chạy tối đa 30 giây, hãy đặt `VisibilityTimeout` của SQS ít nhất gấp 6 lần (tức `180 giây`) theo khuyến nghị của AWS. Nhớ gắn thêm một **Dead-Letter Queue (DLQ)** để tự động gạt các đơn bị lỗi quá 3 lần sang một bên, tránh việc 1 đơn lỗi làm kẹt cả hàng đợi.
3. **Trải nghiệm người dùng trên giao diện (Frontend):** Vì chuyển sang xếp hàng nên bấm nút xong web sẽ chưa báo "Thành công" ngay lập tức, mà cần hiện một dòng ngắn kiểu *"Đang xử lý đơn hàng của bạn..."* rồi tự kiểm tra kết quả sau 1–2 giây (hoặc nhận thông báo đẩy về qua WebSocket). Đổi lại 1–2 giây chờ nhẹ trên màn hình nhưng cả hệ thống phía sau không bao giờ bị sập lúc cao điểm.

---

### Tài liệu tham khảo

* [AWS Prescriptive Guidance - Implement the Serverless Saga Pattern by using AWS Step Functions](https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/implement-the-serverless-saga-pattern-by-using-aws-step-functions.html)
* [AWS Step Functions Developer Guide - Choosing workflow type (Standard vs. Express Workflows)](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-standard-vs-express.html)
* [AWS Compute Blog - Introducing maximum concurrency of AWS Lambda functions when using Amazon SQS as an event source](https://aws.amazon.com/blogs/compute/introducing-maximum-concurrency-of-aws-lambda-functions-when-using-amazon-sqs-as-an-event-source/)
* [AWS Compute Blog - Using Amazon RDS Proxy with AWS Lambda](https://aws.amazon.com/blogs/compute/using-amazon-rds-proxy-with-aws-lambda/)
* [Amazon DynamoDB Developer Guide - Working with items and attributes (Conditional Writes & Atomic Counters)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html#WorkingWithItems.ConditionalUpdate)
* [AWS Serverless Land - Amazon API Gateway REST API to Amazon SQS (Direct Integration Pattern)](https://serverlessland.com/patterns/apigw-sqs-sam)
* [Amazon SQS Developer Guide - Configuring an Amazon SQS queue to trigger an AWS Lambda function (Visibility Timeout & DLQ)](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-lambda-function-trigger.html)
