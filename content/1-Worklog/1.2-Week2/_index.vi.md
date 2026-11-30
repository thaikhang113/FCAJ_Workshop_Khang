---
title: "Worklog Tuần 2"
date: 2026-09-28
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Hiểu và thực hành quản lý định danh, phân quyền truy cập với **AWS Identity and Access Management (IAM)** trên tài khoản Free Plan.
* Biết cách tổ chức và kiểm soát quyền truy cập tài nguyên tại khu vực ap-southeast-2 thông qua **Tags** và **Resource Groups**.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu AWS IAM cơ bản: <br>&emsp; + IAM User, User Group <br>&emsp; + IAM Role, IAM Policy <br>&emsp; + Nguyên tắc Least Privilege và lưu ý trên tài khoản Sign up for AWS (new) (IAM User chỉ dùng cho programmatic access / CLI, không dùng để đăng nhập Console) | 28/09/2026 | 28/09/2026 | <https://000002.awsfcaj.com/vi/> <br> <https://000001.awsfcaj.com/vi/> |
| 3 | - Tham dự sự kiện **AWS Cloud and AI Day Hanoi 2026** (theo dõi phiên Livestream tại văn phòng AWS tầng 26 Bitexco) | 29/09/2026 | 29/09/2026 | |
| 4 | - **Lên văn phòng AWS (tầng 26 Bitexco):** Học tập và thực hành bài lab trực tiếp tại văn phòng <br> - Tìm hiểu cấu trúc JSON của IAM Policy <br> - **Thực hành:** <br>&emsp; + Tạo IAM User (dùng cho AWS CLI / SDK), User Group và IAM Role cho dịch vụ <br>&emsp; + Tự viết Customer Managed Policy giới hạn quyền theo nguyên tắc Least Privilege | 30/09/2026 | 30/09/2026 | <https://000002.awsfcaj.com/vi/> |
| 5 | - Tìm hiểu quản lý tài nguyên bằng Tags & Resource Groups <br> - **Thực hành:** <br>&emsp; + Gắn Tag phân loại tài nguyên tại Region ap-southeast-2 và tạo Resource Group <br>&emsp; + Cấu hình IAM Policy kiểm soát quyền thao tác dựa trên Resource Tags | 01/10/2026 | 01/10/2026 | <https://000027.awsfcaj.com/vi/> <br> <https://000028.awsfcaj.com/vi/> |
| 6 | - Tham dự sự kiện **Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam** tại văn phòng AWS tầng 26 Bitexco | 02/10/2026 | 02/10/2026 | |

### Kết quả đạt được tuần 2:

* Hiểu cơ chế bảo mật và phân quyền trên AWS thông qua **AWS IAM**:
  * Nắm rõ đặc điểm của tài khoản Free Plan mới: đăng nhập giao diện Console dùng AWS Builder ID (AccountFullAccessRole), còn **IAM User** và **IAM Role** được tạo để cấp quyền cho AWS CLI / SDK và các dịch vụ như EC2, Lambda.
* Đọc hiểu được cấu trúc JSON của một **IAM Policy** (Effect, Action, Resource, Condition) và tự tạo được Policy phân quyền theo nguyên tắc Least Privilege.
* Biết cách sử dụng **Tags** và **Resource Groups** tại ap-southeast-2 để gom nhóm, kiểm tra tài nguyên sau mỗi bài lab và cấu hình phân quyền theo Tag.
* Tham dự 2 sự kiện trong tuần tại văn phòng Bitexco (**AWS Cloud and AI Day Hanoi 2026 Livestream** ngày 29/09 và **Fireside Chat with Dr. Werner** ngày 02/10).
