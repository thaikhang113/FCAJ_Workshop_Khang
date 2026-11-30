---
title: "Worklog Tuần 9"
date: 2026-11-16
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Làm quen với kiến trúc **Serverless** cơ bản trên AWS: **AWS Lambda** và **Amazon API Gateway**.
* Hiểu cơ chế truyền tin nhắn và thông báo bất đồng bộ với **Amazon SQS** và **Amazon SNS**.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu khái niệm Serverless và AWS Lambda <br> - **Thực hành:** Tạo hàm Lambda cơ bản kết hợp EventBridge tự động bật/tắt EC2 theo lịch | 16/11/2026 | 16/11/2026 | <https://000022.awsfcaj.com/vi/> |
| 3 | - **Lên văn phòng AWS (tầng 26 Bitexco):** Học tập và thực hành bài lab trực tiếp tại văn phòng <br> - Tìm hiểu kết nối AWS Lambda với S3 và DynamoDB <br> - **Thực hành:** Viết hàm Lambda đọc/ghi bảng DynamoDB và xử lý sự kiện từ S3 <br> - Cuối giờ phụ sắp xếp lại ghế trong phòng học giúp các anh chị trước khi ra về | 17/11/2026 | 17/11/2026 | <https://000078.awsfcaj.com/vi/> |
| 4 | - Tìm hiểu dịch vụ Amazon API Gateway <br> - **Thực hành:** Tạo REST API trên API Gateway tích hợp với hàm AWS Lambda | 18/11/2026 | 18/11/2026 | <https://000066.awsfcaj.com/vi/> |
| 5 | - **Thực hành kết nối Frontend với Serverless Backend:** <br>&emsp; + Cấu hình CORS và Deploy API trên API Gateway <br>&emsp; + Kết nối giao diện web tĩnh trên S3 gọi vào API Gateway | 19/11/2026 | 19/11/2026 | <https://000079.awsfcaj.com/vi/> |
| 6 | - Tìm hiểu hàng đợi tin nhắn Amazon SQS và dịch vụ thông báo Amazon SNS <br> - **Thực hành:** Tạo SNS Topic và SQS Queue gửi/nhận tin nhắn thử nghiệm; thảo luận nhóm chọn đề tài Workshop | 20/11/2026 | 20/11/2026 | <https://000077.awsfcaj.com/vi/> <br> <https://000083.awsfcaj.com/vi/> |
| 7 | - Tham dự sự kiện **AWS Student Community Day Vietnam 2026** tại văn phòng AWS tầng 26 Bitexco | 21/11/2026 | 21/11/2026 | |

### Kết quả đạt được tuần 9:

* Hiểu cơ chế vận hành theo sự kiện và cách tính phí theo lượt chạy thực tế của **AWS Lambda**.
* Triển khai thành công mô hình web Serverless cơ bản kết hợp:
  * **Amazon S3** (Host giao diện web tĩnh)
  * **Amazon API Gateway** (Cổng giao tiếp REST API có bật CORS)
  * **AWS Lambda** (Xử lý logic backend)
  * **Amazon DynamoDB** (Lưu trữ dữ liệu)
* Nắm được vai trò của **Amazon SQS** (hàng đợi xử lý bất đồng bộ) và **Amazon SNS** (gửi thông báo).
* Thống nhất hướng đề tài Workshop với nhóm; ngoài ra cuối giờ chiều ngày 17/11 trên văn phòng đã ở lại phụ các anh chị sắp xếp lại ghế gọn gàng trước khi ra về.
* Tham dự sự kiện **AWS Student Community Day Vietnam 2026** ngày 21/11/2026 tại tầng 26 Bitexco, học về bảo mật máy chủ EC2 (không mở 0.0.0.0/0 bừa bãi) và giao lưu với các bạn, các Lead từ nhiều trường đại học.
