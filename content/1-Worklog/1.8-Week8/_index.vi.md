---
title: "Worklog Tuần 8"
date: 2026-11-09
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Biết cách theo dõi hệ thống, xem log và cài đặt cảnh báo với **Amazon CloudWatch** và **VPC Flow Logs** tại khu vực `ap-southeast-2`.
* Thực hành quản lý và truy cập máy chủ EC2 từ xa an toàn bằng **AWS Systems Manager (Session Manager)**.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu dịch vụ giám sát Amazon CloudWatch (hạn mức Always Free 10 custom metrics & 1M API requests): <br>&emsp; + CloudWatch Metrics & Logs <br>&emsp; + CloudWatch Dashboards <br>&emsp; + CloudWatch Alarms | 09/11/2026 | 09/11/2026 | <https://000008.awsfcaj.com/vi/> |
| 3 | - **Thực hành Amazon CloudWatch tại `ap-southeast-2`:** <br>&emsp; + Tạo CloudWatch Dashboard theo dõi thông số CPU và mạng của EC2 <br>&emsp; + Cấu hình CloudWatch Alarm kết hợp Amazon SNS gửi cảnh báo email khi CPU vượt ngưỡng | 10/11/2026 | 10/11/2026 | <https://000008.awsfcaj.com/vi/> |
| 4 | - Tìm hiểu dịch vụ quản trị hệ thống AWS Systems Manager (SSM) <br> - Tìm hiểu cơ chế kết nối vào EC2 không cần mở cổng SSH hay dùng Bastion Host | 11/11/2026 | 11/11/2026 | <https://000031.awsfcaj.com/vi/> |
| 5 | - **Thực hành SSM Session Manager:** <br>&emsp; + Gắn IAM Role `AmazonSSMManagedInstanceCore` cho EC2 `t3.micro` <br>&emsp; + Kết nối thẳng vào cửa sổ terminal của EC2 trên trình duyệt qua **Session Manager** | 12/11/2026 | 12/11/2026 | <https://000058.awsfcaj.com/vi/> |
| 6 | - Tìm hiểu giám sát lưu lượng mạng với VPC Flow Logs <br> - **Thực hành:** Bật VPC Flow Logs đẩy log về CloudWatch Logs để kiểm tra các gói tin `ACCEPT` / `REJECT`, sau đó tắt và dọn dẹp tài nguyên lab | 13/11/2026 | 13/11/2026 | <https://000074.awsfcaj.com/vi/> |

### Kết quả đạt được tuần 8:

* Sử dụng thành công **Amazon CloudWatch** (nằm trong danh mục Always Free trên tài khoản Free Plan) để tạo bảng theo dõi (Dashboard) và thiết lập cảnh báo tự động (Alarms) qua email.
* Biết cách bật và đọc **VPC Flow Logs** trên CloudWatch Logs để kiểm tra kết nối mạng và gỡ lỗi Security Group / NACL tại `ap-southeast-2`.
* Hiểu cách vận hành của **AWS Systems Manager** và thực hành kết nối thẳng vào terminal của EC2 trên trình duyệt bằng **SSM Session Manager** mà không cần mở port 22 hay giữ file khóa SSH.
