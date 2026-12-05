---
title: "Build và đóng gói ứng dụng"
date: 2026-11-30T00:00:00+07:00
weight: 1
chapter: false
aliases: ["/vi/5-workshop/5.4-aws/5.4.2-package/"]
pre: " <b> 5.4.1. </b> "
---

### 1. Build giao diện và chuẩn bị mã Lambda

Mở **PowerShell** tại thư mục **Match-JD-CV** đã clone ở [5.3]({{< relref "5-Workshop/5.3-Local" >}}). Nếu chưa cài dependency, chạy:

```powershell
npm.cmd ci --ignore-scripts
```

Build giao diện:

```powershell
npm.cmd run build
```

Sau khi build thành công, đóng gói mã chạy trên Lambda:

```powershell
npm.cmd run package:aws
```

Khi thấy **AWS artifact ready**, mở **Match-JD-CV → .aws-build** trong File Explorer.

### 2. Tạo tệp ZIP bằng File Explorer

1. **Mở bên trong** thư mục **.aws-build**. Chọn toàn bộ nội dung, gồm **backend**, **dist**, **node_modules**, **shared** và các tệp JSON.
2. Nhấp phải và chọn **Compress to ZIP file** trên Windows 11. Nếu không thấy, chọn **Show more options → Send to → Compressed (zipped) folder**.
3. Đặt tên **jd-match-cv-lambda.zip**. Mở thử tệp ZIP trong File Explorer: **backend** và **dist** phải nằm ngay ở cấp đầu. Nếu mở ZIP thấy một thư mục **.aws-build** bọc ngoài, quay lại nén **nội dung** bên trong.

Giữ lại tệp ZIP. Sang mục [5.4.2 — Tạo stack và bucket artifact]({{< relref "5-Workshop/5.4-AWS/5.4.2-artifacts" >}}) để tạo bucket, rồi tải tệp ZIP lên S3 theo hướng dẫn ở [mục 5.4.3]({{< relref "5-Workshop/5.4-AWS/5.4.3-deploy" >}}).
