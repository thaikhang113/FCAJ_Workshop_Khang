---
title: "Worklog Tuần 6"
date: 2026-10-26
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Nắm vững cách lưu trữ đối tượng và host website tĩnh trên **Amazon S3**, kết hợp bảo mật S3 và **VPC Endpoint**.
* Biết cách phân phối nội dung toàn cầu với **Amazon CloudFront**.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tham dự sự kiện **“Smart Plushies for Children”** phối hợp cùng Operation Smile Vietnam tại phòng EC2 tầng 36 Bitexco | 26/10/2026 | 26/10/2026 | |
| 3 | - **Lên văn phòng AWS (tầng 26 Bitexco):** Học tập và thực hành Amazon S3 trực tiếp tại văn phòng <br> - Tìm hiểu Amazon S3 cơ bản (Bucket, Object, Storage Classes, Versioning) <br> - **Thực hành:** <br>&emsp; + Tạo S3 Bucket, bật Versioning <br>&emsp; + Tải source code và cấu hình Static Website Hosting trên S3 | 27/10/2026 | 27/10/2026 | <https://000057.awsfcaj.com/vi/> |
| 4 | - Tìm hiểu bảo mật cho Amazon S3 <br> - **Thực hành:** <br>&emsp; + Cấu hình Block Public Access và Bucket Policy <br>&emsp; + Bật mã hóa dữ liệu và tạo Pre-signed URL chia sẻ file tạm thời | 28/10/2026 | 28/10/2026 | <https://000069.awsfcaj.com/vi/> |
| 5 | - Tìm hiểu mạng phân phối nội dung Amazon CloudFront <br> - **Thực hành:** Tạo CloudFront Distribution kết nối với S3 Bucket để tăng tốc độ tải trang và bảo vệ bucket gốc | 29/10/2026 | 29/10/2026 | <https://000094.awsfcaj.com/vi/> |
| 6 | - Tìm hiểu kết nối riêng tư tới S3 qua VPC Endpoints <br> - **Thực hành:** Tạo Gateway VPC Endpoint để EC2 trong Private Subnet truy cập S3 không qua Internet, sau đó Empty và xóa S3 Bucket lab | 30/10/2026 | 30/10/2026 | <https://000111.awsfcaj.com/vi/> |

### Kết quả đạt được tuần 6:

* Tham dự sự kiện cộng đồng **“Smart Plushies for Children”** ngày 26/10/2026 cùng Operation Smile Vietnam, trực tiếp lắp ráp và nạp chip cảm biến phát âm thanh tương tác cho gấu bông tặng trẻ em học STEM.
* Hiểu rõ cơ chế lưu trữ đối tượng trên **Amazon S3**, các hạng lưu trữ (Storage Classes) và tính năng quản lý phiên bản (**Versioning**).
* Triển khai thành công trang web tĩnh trên **Amazon S3** kết hợp phân phối qua **Amazon CloudFront** (khóa truy cập trực tiếp vào S3, chỉ cho phép đọc qua CloudFront).
* Nắm được các phương pháp bảo mật S3 (Bucket Policy, Block Public Access, mã hóa, Pre-signed URL).
* Cấu hình thành công **Gateway VPC Endpoint** giúp máy chủ trong Private Subnet kết nối nội bộ tới S3 an toàn và tiết kiệm chi phí NAT Gateway.
