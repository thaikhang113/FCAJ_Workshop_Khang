---
title: "Worklog Tuần 5"
date: 2026-10-19
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Thiết lập môi trường phát triển trên máy tính kết nối trực tiếp tới khu vực ap-southeast-2 bằng **AWS Toolkit for VS Code**.
* Hiểu và cấu hình được cân bằng tải **Application Load Balancer (ALB)** kết hợp tự động mở rộng với **EC2 Auto Scaling** (sử dụng dòng t3.micro).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu công cụ lập trình tích hợp AWS Toolkit for VS Code <br> - **Thực hành:** Cài đặt VS Code, extension AWS Toolkit và kết nối với tài khoản tại Region ap-southeast-2 | 19/10/2026 | 19/10/2026 | <https://000087.awsfcaj.com/vi/> |
| 3 | - Tìm hiểu lý thuyết về tính sẵn sàng cao (High Availability) và cân bằng tải Elastic Load Balancing (ALB, NLB) <br> - Tìm hiểu cơ chế Target Group và Health Check | 20/10/2026 | 20/10/2026 | <https://000006.awsfcaj.com/vi/> |
| 4 | - Tìm hiểu dịch vụ tự động co giãn máy chủ Amazon EC2 Auto Scaling: <br>&emsp; + Launch Template (t3.micro) <br>&emsp; + Auto Scaling Group (Min, Max, Desired Capacity) <br>&emsp; + Scaling Policies | 21/10/2026 | 21/10/2026 | <https://000006.awsfcaj.com/vi/> |
| 5 | - **Lên văn phòng AWS (tầng 26 Bitexco):** Thực hành bài lab EC2 Auto Scaling tại ap-southeast-2 trực tiếp tại văn phòng: <br>&emsp; + Tạo Launch Template (t3.micro) cài sẵn Web Server <br>&emsp; + Cấu hình Target Group và Application Load Balancer trải trên 2 AZ (ap-southeast-2a, ap-southeast-2b) <br>&emsp; + Tạo Auto Scaling Group gắn với ALB | 22/10/2026 | 22/10/2026 | <https://000006.awsfcaj.com/vi/> <br> <https://000101.awsfcaj.com/vi/> |
| 6 | - **Lên văn phòng AWS (tầng 26 Bitexco):** Thực hành kiểm thử khả năng chịu lỗi trực tiếp tại văn phòng: <br>&emsp; + Tắt thử 1 EC2 instance để kiểm tra Auto Scaling Group tự động bật máy mới thay thế <br>&emsp; + Xóa hoàn toàn Auto Scaling Group, ALB và Target Group sau khi hoàn thành lab để bảo toàn credit | 23/10/2026 | 23/10/2026 | <https://000006.awsfcaj.com/vi/> |
| 7 | - **Tham gia sự kiện:** Meetup First Cloud AI Journey (24/10/2026) tại tầng 26 Bitexco (nghe 5 phiên chia sẻ về Voice AI, AWS RAM, AWS Pentest / Security Agent, Amazon Bedrock AgentCore và Kiro Crew) | 24/10/2026 | 24/10/2026 | Sự kiện cộng đồng FCAJ |

### Kết quả đạt được tuần 5:

* Cài đặt và sử dụng thành công **AWS Toolkit for VS Code** để quản lý tài nguyên tại khu vực ap-southeast-2 trực tiếp từ trình soạn thảo code trên máy tính.
* Triển khai và kết nối thành công **Application Load Balancer (ALB)** với **EC2 Auto Scaling Group** dùng dòng máy t3.micro:
  * Phân phối lưu lượng truy cập web đồng đều qua các máy chủ EC2 ở nhiều Availability Zone thuộc Region Sydney (ap-southeast-2a, ap-southeast-2b).
  * Kiểm chứng được cơ chế **Health Check** và khả năng tự phục hồi khi có máy chủ gặp sự cố.
* Thực hiện dọn dẹp đầy đủ Load Balancer và Auto Scaling Group ngay sau buổi lab.
* Tham gia đầy đủ buổi **Meetup First Cloud AI Journey (24/10/2026)**, mở rộng góc nhìn về xử lý âm thanh với Voice AI, hệ thống kiểm thử bảo mật, Amazon Bedrock và cách ứng dụng AI Agent với Kiro Crew.
