---
title: "Worklog Tuần 10"
date: 2026-11-23
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Tìm hiểu cơ bản về **Docker Container** và cách lưu trữ, điều phối Container trên AWS với **Amazon ECR** và **Amazon ECS** (các dịch vụ Container được hỗ trợ trên Free Plan tại `ap-southeast-2`).
* Cùng nhóm hoàn thiện bản đề xuất dự án (**Proposal**), dự toán chi phí bằng **AWS Pricing Calculator** và viết **Blog** nhóm.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu khái niệm Container và Docker cơ bản <br> - **Thực hành:** Cài đặt Docker, viết `Dockerfile` đóng gói ứng dụng web nhỏ thành Docker Image và chạy thử trên máy | 23/11/2026 | 23/11/2026 | <https://000015.awsfcaj.com/vi/> |
| 3 | - Tìm hiểu kho chứa container Amazon Elastic Container Registry (ECR) và dịch vụ điều phối Amazon ECS <br> - Tìm hiểu các thành phần: Cluster, Task Definition, Service | 24/11/2026 | 24/11/2026 | <https://000016.awsfcaj.com/vi/> |
| 4 | - **Thực hành Amazon ECR & Amazon ECS tại `ap-southeast-2`:** <br>&emsp; + Tạo repository trên Amazon ECR và dùng AWS CLI / Docker push image lên ECR <br>&emsp; + Tạo ECS Cluster và Task Definition chạy thử ứng dụng web rồi dọn dẹp tài nguyên sau buổi lab | 25/11/2026 | 25/11/2026 | <https://000016.awsfcaj.com/vi/> |
| 5 | - Tìm hiểu cách phân tích và ước tính chi phí hệ thống trên AWS <br> - **Thực hành:** Cùng nhóm hoàn thiện **Proposal** và lập bảng dự toán chi phí đề tài tại Region `ap-southeast-2` bằng **AWS Pricing Calculator** | 26/11/2026 | 26/11/2026 | <https://000034.awsfcaj.com/vi/> <br> <https://calculator.aws/> |
| 6 | - Cùng nhóm tổng hợp kiến thức, viết và chỉnh sửa 03 bài **Blog kỹ thuật** để đăng lên cộng đồng AWS Study Group | 27/11/2026 | 27/11/2026 | <https://hcm-rules.awsfcaj.com/project/content> |

### Kết quả đạt được tuần 10:

* Hiểu sự khác biệt giữa Container và máy ảo, biết cách viết `Dockerfile` và đóng gói ứng dụng thành Docker Image.
* Thực hành đẩy image lên **Amazon ECR** và chạy thử container trên **Amazon ECS** tại khu vực `ap-southeast-2` (nằm trong danh mục dịch vụ Container được hỗ trợ trên Free Plan).
* Hoàn thiện nội dung bản **Proposal** của nhóm và lập được bảng ước tính chi phí hàng tháng trên **AWS Pricing Calculator**.
* Hoàn tất biên soạn các bài **Blog** chia sẻ kiến thức của nhóm.
