---
title: "Worklog Tuần 4"
date: 2026-10-12
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Nắm vững cách khởi tạo, kết nối và quản lý máy chủ ảo **Amazon Elastic Compute Cloud (EC2)** (sử dụng dòng **`t3.micro`** được hỗ trợ trên Free Plan tại `ap-southeast-2`).
* Thực hành gắn ổ cứng **Amazon EBS**, sao lưu Snapshot và cấp quyền an toàn cho ứng dụng thông qua **IAM Role for EC2**.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu EC2 cơ bản tại Region `ap-southeast-2`: <br>&emsp; + Instance types hỗ trợ Free Tier (`t3.micro`) <br>&emsp; + Amazon Linux 2023 AMI & Key Pair (`.pem`) <br>&emsp; + Elastic IP <br> - Các cách kết nối SSH vào EC2 | 12/10/2026 | 12/10/2026 | <https://000004.awsfcaj.com/vi/> |
| 3 | - **Thực hành khởi tạo và kết nối EC2:** <br>&emsp; + Tạo EC2 instance (`t3.micro`) tại Public Subnet thuộc `ap-southeast-2` và kết nối qua SSH <br>&emsp; + Tạo EC2 tại Private Subnet và kết nối thông qua Bastion Host | 13/10/2026 | 13/10/2026 | <https://000004.awsfcaj.com/vi/> |
| 4 | - Tìm hiểu lưu trữ khối với Amazon EBS <br> - **Thực hành:** <br>&emsp; + Tạo và gắn (Attach) thêm EBS Volume (`gp3`) vào EC2 trong cùng Availability Zone (`ap-southeast-2a`) <br>&emsp; + Tạo bản sao lưu EBS Snapshot và khôi phục Volume | 14/10/2026 | 14/10/2026 | <https://000004.awsfcaj.com/vi/> <br> <https://000088.awsfcaj.com/vi/> |
| 5 | - Tìm hiểu cách cấp quyền cho máy chủ với IAM Role for EC2 <br> - **Thực hành:** Tạo IAM Role và gắn trực tiếp vào EC2 Instance để gọi dịch vụ AWS mà không cần lưu Access Key | 15/10/2026 | 15/10/2026 | <https://000048.awsfcaj.com/vi/> |
| 6 | - Tìm hiểu EC2 User Data <br> - **Thực hành:** <br>&emsp; + Dùng User Data tự động cài đặt Web Server khi khởi tạo EC2 `t3.micro` <br>&emsp; + Dọn dẹp (Terminate) các EC2 instance và xóa EBS Volume (`available`) sau buổi lab để không hao hụt credit | 16/10/2026 | 16/10/2026 | <https://000004.awsfcaj.com/vi/> |

### Kết quả đạt được tuần 4:

* Nắm vững các thành phần cấu hình của **Amazon EC2** tại khu vực `ap-southeast-2` (chọn đúng dòng máy **`t3.micro`** và `Amazon Linux 2023 AMI` được hỗ trợ cho tài khoản Free Plan).
* Thực hành khởi tạo và kết nối SSH thành công vào máy chủ EC2 ở cả Public Subnet và Private Subnet.
* Biết cách quản lý ổ cứng **Amazon EBS**:
  * Tạo mới, gắn thêm EBS Volume vào EC2 nằm cùng Availability Zone (ví dụ `ap-southeast-2a`).
  * Tạo bản sao lưu **EBS Snapshot** và nhớ xóa các EBS Volume không còn gắn với máy chủ để tránh bị trừ credit ngầm.
* Cấu hình thành công **IAM Role for EC2**, hiểu rõ quy tắc bảo mật không lưu cứng Access Key / Secret Key trên máy chủ.
* Biết cách sử dụng script **User Data** để tự động cài đặt và khởi chạy Web Server ngay khi EC2 vừa bật lên.
