---
title: "Worklog Tuần 7"
date: 2026-11-02
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Hiểu và thực hành cơ sở dữ liệu quan hệ với **Amazon RDS** (sử dụng dòng **`db.t3.micro`** được hỗ trợ trên Free Plan) và cơ sở dữ liệu NoSQL với **Amazon DynamoDB** tại `ap-southeast-2`.
* Biết cách thiết lập sao lưu dữ liệu tự động với **AWS Backup**.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu cơ sở dữ liệu quan hệ Amazon RDS: <br>&emsp; + DB Instance (`db.t3.micro`) & DB Engines (MySQL, PostgreSQL, Aurora) <br>&emsp; + Multi-AZ & Read Replicas | 02/11/2026 | 02/11/2026 | <https://000005.awsfcaj.com/vi/> |
| 3 | - **Thực hành Amazon RDS tại `ap-southeast-2`:** <br>&emsp; + Tạo DB Subnet Group và khởi tạo RDS (`db.t3.micro`) trong Private Subnet <br>&emsp; + Cấu hình Security Group chỉ cho phép EC2 kết nối tới RDS (không mở `0.0.0.0/0`) | 03/11/2026 | 03/11/2026 | <https://000005.awsfcaj.com/vi/> |
| 4 | - Tìm hiểu cơ sở dữ liệu NoSQL Amazon DynamoDB (dịch vụ Always Free): <br>&emsp; + Table, Item, Attribute <br>&emsp; + Partition Key & Sort Key <br>&emsp; + On-Demand vs Provisioned Capacity (miễn phí 25 GB + 25 RCU/WCU) | 04/11/2026 | 04/11/2026 | <https://000060.awsfcaj.com/vi/> |
| 5 | - **Thực hành Amazon DynamoDB:** <br>&emsp; + Tạo bảng DynamoDB trên Console tại `ap-southeast-2` <br>&emsp; + Thêm, sửa, xóa và truy vấn dữ liệu (`Query`, `Scan`) qua Console & AWS CLI | 05/11/2026 | 05/11/2026 | <https://000060.awsfcaj.com/vi/> |
| 6 | - Tìm hiểu sao lưu dữ liệu tập trung với AWS Backup <br> - **Thực hành:** <br>&emsp; + Tạo Backup Vault và Backup Plan định kỳ <br>&emsp; + Xóa RDS Instance sau khi học xong (bỏ chọn *Create final snapshot* để tránh tốn phí lưu trữ ngầm) | 06/11/2026 | 06/11/2026 | <https://000013.awsfcaj.com/vi/> |

### Kết quả đạt được tuần 7:

* Phân biệt được trường hợp sử dụng cơ sở dữ liệu quan hệ (**Amazon RDS**) và phi quan hệ (**Amazon DynamoDB**).
* Khởi tạo và kết nối thành công từ máy chủ ứng dụng EC2 vào **Amazon RDS (`db.t3.micro`)** đặt trong Private Subnet tại khu vực `ap-southeast-2`; nhớ kỹ quy tắc bỏ chọn *Create final snapshot* khi xóa DB thực hành để không bị trừ credit lưu trữ.
* Thiết kế bảng **Amazon DynamoDB** (tận dụng hạn mức Always Free 25 GB) với khóa chính (Partition Key, Sort Key) và thực hiện được các thao tác thêm/sửa/xóa/truy vấn dữ liệu.
* Biết cách cấu hình **AWS Backup** để lập lịch sao lưu tự động cho các dịch vụ lưu trữ và cơ sở dữ liệu.
