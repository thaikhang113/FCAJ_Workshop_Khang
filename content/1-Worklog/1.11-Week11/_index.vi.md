---
title: "Worklog Tuần 11"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Hoàn thiện, kiểm thử triển khai thực tế dự án nhóm **Match JD-CV** trên AWS và nộp đầy đủ báo cáo thực tập, bài Workshop trước hạn.
* Tìm hiểu thêm về xác thực người dùng với **Amazon Cognito**, bộ nhớ đệm với **Amazon ElastiCache** và mô hình ứng dụng web có tính sẵn sàng cao.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Hoàn thiện mã nguồn module Auth/Profile/Documents trên nhánh feat/auth-profile-docs của repo Match-JD-CV <br> - **Thực hành kiểm thử AWS End-to-End (ap-southeast-2):** Triển khai thử stack lab jd-match-cv-workshop qua AWS CloudShell, kiểm tra website Function URL, nộp CV PDF, kiểm chứng ReviewWorker và chạy dọn dẹp sạch toàn bộ tài nguyên <br> - Hoàn thiện báo cáo thực tập, file Summary kỹ thuật nhóm và nộp bài Workshop trên FCAJ Portal | 30/11/2026 | 30/11/2026 | <https://hcm-rules.awsfcaj.com/instructions/workshop> |
| 3 | - Tìm hiểu dịch vụ xác thực người dùng Amazon Cognito: <br>&emsp; + User Pools (đăng ký, đăng nhập, quản lý người dùng, JWT tokens) <br>&emsp; + Identity Pools (cấp quyền tạm thời truy cập dịch vụ AWS) <br> - Phối hợp nhóm rà soát cập nhật tài liệu README và nhánh main trên repo Match-JD-CV | 01/12/2026 | 01/12/2026 | <https://000081.awsfcaj.com/vi/> |
| 4 | - Tìm hiểu bộ nhớ đệm trong bộ nhớ với Amazon ElastiCache: <br>&emsp; + Phân biệt Redis/Valkey và Memcached <br>&emsp; + Chiến lược Cache-Aside và cách giảm tải đọc cho cơ sở dữ liệu | 02/12/2026 | 02/12/2026 | <https://000061.awsfcaj.com/vi/> |
| 5 | - Xem và phân tích bài lab xây dựng ứng dụng web có tính sẵn sàng cao (High Availability Web Application): <br>&emsp; + Kiến trúc Multi-AZ kết hợp Application Load Balancer, Auto Scaling Group và cơ sở dữ liệu dự phòng | 03/12/2026 | 03/12/2026 | <https://000101.awsfcaj.com/vi/> |
| 6 | - Ôn tập lại các dịch vụ AWS đã học và rà soát phản hồi, bổ sung bản hướng dẫn Workshop mới nhất kèm bộ ảnh minh họa chi tiết của nhóm vào báo cáo | 04/12/2026 | 04/12/2026 | <https://cloudjourney.awsfcaj.com/vi/> |

### Kết quả đạt được tuần 11:

* Kiểm thử thành công toàn bộ vòng đời triển khai và dọn dẹp lab **JD Match CV** trên AWS CloudShell tại ap-southeast-2 (từ bước đóng gói, triển khai CloudFormation/SAM, seed 54 tin mẫu, mở web Function URL, ứng viên nộp PDF đến ReviewWorker cập nhật completed và dọn sạch 100% tài nguyên sau khi test).
* Hoàn tất nộp báo cáo thực tập cá nhân trên **FCAJ Portal** và phối hợp cùng nhóm hoàn thiện bộ tài liệu kỹ thuật nộp trên **FCAJ Submission**.
* Nắm được vai trò của **Amazon Cognito** trong quản lý danh tính người dùng ứng dụng web/mobile và cơ chế giảm độ trễ đọc dữ liệu với **Amazon ElastiCache**.
* Củng cố tư duy thiết kế hệ thống web có tính sẵn sàng cao (Multi-AZ, ALB, Auto Scaling) và cập nhật đồng bộ bản hướng dẫn Workshop mới nhất cùng bộ ảnh minh họa có chú thích của nhóm lên trang báo cáo.
