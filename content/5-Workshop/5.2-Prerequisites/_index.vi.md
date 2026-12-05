---
title: "Điều kiện tiên quyết"
date: 2026-11-30T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### 1. Cài công cụ trên Windows

| Công cụ | Dùng để làm gì |
| --- | --- |
| [Git](https://git-scm.com/downloads/win) | Clone mã nguồn |
| [Node.js 22 LTS](https://nodejs.org/en/download), từ 22.13.0, kèm npm | Build và chạy ứng dụng; cùng dòng runtime với Lambda |

Mở **PowerShell** mới sau khi cài Git và Node.js/npm. Dùng File Explorer để nén gói, trình duyệt để thao tác trên AWS Console và CloudShell cho bước nạp mẫu.

### 2. Chuẩn bị tài khoản và CV mẫu

Dùng tài khoản AWS được phép tạo tài nguyên lab. Phiên Console cần quyền triển khai CloudFormation, S3, Lambda, DynamoDB, IAM, SQS và CloudWatch. Bước nạp dữ liệu cần được mở CloudShell và đọc, ghi bảng lab. Function URL mở từ Internet; các chức năng riêng vẫn cần đăng nhập ứng dụng.

Tạo CV giả một trang với các kỹ năng như HTML, CSS, JavaScript, React. Xuất **cv-mau.pdf** có chữ chọn được để thử worker. Dùng dữ liệu giả và [dọn lab]({{< relref "5-Workshop/5.6-Cleanup" >}}) sau khi thực hành.

Tiếp theo: [5.3 — Chạy local]({{< relref "5-Workshop/5.3-Local" >}}).
