---
title: "Worklog Tuần 3"
date: 2026-10-05
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Hiểu kiến thức mạng đám mây cơ bản và tự thiết lập được hạ tầng mạng ảo **Amazon Virtual Private Cloud (VPC)** tại khu vực ap-southeast-2.
* Cấu hình được Public/Private Subnet, Internet Gateway, NAT Gateway, Route Table, Security Group, NACL và kết nối **VPC Peering** (cùng Region ap-southeast-2).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Ôn tập kiến thức mạng (IP, CIDR, Subnet, Routing) <br> - Tìm hiểu các thành phần trong Amazon VPC: <br>&emsp; + Public Subnet & Private Subnet <br>&emsp; + Internet Gateway & NAT Gateway <br>&emsp; + Route Table | 05/10/2026 | 05/10/2026 | <https://000003.awsfcaj.com/vi/> |
| 3 | - **Lên văn phòng AWS (tầng 26 Bitexco):** Học tập và thực hành tạo mạng VPC (Phần 1) trực tiếp tại văn phòng: <br>&emsp; + Tạo Custom VPC tại Region ap-southeast-2 <br>&emsp; + Chia các Public Subnet và Private Subnet trên 2 Availability Zone (ap-southeast-2a, ap-southeast-2b) | 06/10/2026 | 06/10/2026 | <https://000003.awsfcaj.com/vi/> |
| 4 | - **Thực hành tạo mạng VPC (Phần 2):** <br>&emsp; + Tạo và gắn Internet Gateway vào VPC <br>&emsp; + Tạo NAT Gateway tại Public Subnet <br>&emsp; + Cấu hình Route Table cho Public và Private Subnet | 07/10/2026 | 07/10/2026 | <https://000003.awsfcaj.com/vi/> |
| 5 | - Tìm hiểu bảo mật mạng trong VPC: Security Group và Network ACL <br> - **Thực hành:** Cấu hình Inbound/Outbound Rules cho Security Group và kiểm thử chặn IP bằng Network ACL | 08/10/2026 | 08/10/2026 | <https://000003.awsfcaj.com/vi/> |
| 6 | - Tìm hiểu kết nối liên mạng với VPC Peering <br> - **Thực hành:** <br>&emsp; + Thiết lập VPC Peering giữa 2 VPC nằm trong cùng Region ap-southeast-2 và cập nhật Route Table <br>&emsp; + Xóa ngay NAT Gateway và giải phóng Elastic IP sau khi hoàn thành lab để tránh hao hụt credit | 09/10/2026 | 09/10/2026 | <https://000019.awsfcaj.com/vi/> |

### Kết quả đạt được tuần 3:

* Hiểu rõ kiến trúc mạng **Amazon VPC** và biết cách chia dải địa chỉ IP CIDR cho các Subnet trên các Availability Zone thuộc ap-southeast-2 (ap-southeast-2a, ap-southeast-2b).
* Tự triển khai thành công một VPC hoàn chỉnh bao gồm:
  * **Public Subnet**: Định tuyến ra ngoài qua Internet Gateway để đặt Web Server / Load Balancer.
  * **Private Subnet**: Đi ra Internet tải bản cập nhật một chiều qua NAT Gateway, bảo vệ máy chủ bên trong.
* Phân biệt và cấu hình thành công hai lớp tường lửa mạng (**Security Group** và **Network ACL**).
* Thực hành kết nối thông suốt giữa 2 mạng VPC trong cùng Region ap-southeast-2 thông qua **VPC Peering** và xóa ngay NAT Gateway, giải phóng Elastic IP sau khi làm lab để tránh phát sinh phí.
