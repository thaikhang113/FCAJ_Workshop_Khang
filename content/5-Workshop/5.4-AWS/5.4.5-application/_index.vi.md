---
title: "Nạp dữ liệu mẫu và mở website AWS"
date: 2026-11-30T00:00:00+07:00
weight: 5
chapter: false
aliases: ["/vi/5-workshop/5.4-aws/5.4.6-application/"]
pre: " <b> 5.4.5. </b> "
---

### 1. Mở CloudShell trên trình duyệt

AWS Console không có form nạp dữ liệu riêng cho ứng dụng. Dùng script dự án trong **AWS CloudShell** để tạo tin, công ty và hai tài khoản mẫu trước khi mở website.

Trong **AWS Console**, dùng cùng tài khoản đã tạo stack và chọn vùng **Asia Pacific (Singapore)**. Trên thanh công cụ, bấm biểu tượng **CloudShell (>_)** ngay bên trái chuông thông báo.

![Biểu tượng CloudShell nằm bên trái chuông thông báo trên thanh công cụ AWS Console](../../../../images/jd-match-cv/workshop/annotated/5-4-5-cloudshell-toolbar.png)

CloudShell chạy trên AWS và không truy cập được thư mục trên máy Windows, ví dụ `D:\FCJ\Match-JD-CV`. Giữ nguyên bản clone trên ổ D:. `~/Match-JD-CV-lab` là thư mục riêng trong CloudShell, dùng để chạy script nạp dữ liệu.

Chạy từng lệnh dưới đây trong **CloudShell**. Nếu đã clone đúng repo **Match-JD-CV** vào `~/Match-JD-CV-lab` trong CloudShell, bỏ qua lệnh `git clone` và bắt đầu từ lệnh `cd`.

```bash
git clone https://github.com/HauTrungThanh/Match-JD-CV.git ~/Match-JD-CV-lab
```

```bash
cd ~/Match-JD-CV-lab
```

```bash
git switch --detach 0dd11ef787d884475cca59b8dee3d38e0ce78331
```

```bash
npm ci --omit=dev --ignore-scripts
```

### 2. Nạp dữ liệu mẫu

Script cần profile có tên. Hai lệnh sau tạo cấu hình tạm để script dùng quyền của phiên Console hiện tại. Không cần gửi, dán hoặc tạo access key:

```bash
mkdir -p .local
```

```bash
printf '[profile jdmatch-cloudshell]\ncredential_process = env -u AWS_PROFILE -u AWS_DEFAULT_PROFILE -u AWS_CONFIG_FILE aws configure export-credentials --format process\n' > .local/cloudshell-aws-config
```

Trong lệnh dưới, thay **YOUR_TABLE_NAME**, **YOUR_CV_BUCKET_NAME** bằng giá trị trong **CloudFormation → Outputs**. Email phải khớp **AdminEmail** ở [5.4.3]({{< relref "5-Workshop/5.4-AWS/5.4.3-deploy" >}}). Chỉ chạy vào tài nguyên thuộc lab của bạn.

```bash
AWS_CONFIG_FILE="$PWD/.local/cloudshell-aws-config" AWS_PROFILE=jdmatch-cloudshell AWS_REGION=ap-southeast-1 node scripts/seed-aws.mjs --table 'YOUR_TABLE_NAME' --bucket 'YOUR_CV_BUCKET_NAME' --admin-email 'hr.admin@jdmatch.example' --seed-demo
```

Đợi kết quả **seeded: true** và **jobs** lớn hơn 0. Nếu báo lỗi quyền DynamoDB, nhờ quản trị viên cấp quyền đọc và ghi bảng lab cho phiên Console.

### 3. Lấy tài khoản thử và mở website

Trong kết quả nạp dữ liệu ở CloudShell, tìm trường **`accessFile`** và sao chép toàn bộ đường dẫn có dạng `.../app-access.json`. Sau đó, chọn **Actions → Download file**, dán đường dẫn vừa sao chép vào **ô nhập đường dẫn tệp** và bấm **Download**. Dùng đường dẫn thực tế từ kết quả, gồm cả thư mục phía trước `app-access.json`.

Mở tệp `app-access.json` vừa tải trong thư mục **Downloads (Tải xuống)**. Trong tệp, lấy thông tin theo vai trò:

- **Ứng viên:** tìm mục `candidate`, lấy giá trị `email` và `password`.
- **HR:** tìm mục `recruiter`, lấy giá trị `email` và `password`.

Khi cần đăng nhập trên website, điền hai giá trị đó vào ô **Email** và **Mật khẩu** trong form **Đăng nhập**.

Quay lại **CloudFormation → stack ứng dụng → Outputs**, bấm **FunctionUrl** để mở website. Kiểm tra website tải được và dữ liệu mẫu đã hiển thị.

Tham khảo nếu cần: [5.4.6 — Luồng xử lý CV]({{< relref "5-Workshop/5.4-AWS/5.4.6-worker" >}}) và [5.4.7 — Kiểm thử đầu cuối]({{< relref "5-Workshop/5.4-AWS/5.4.7-end-to-end" >}}).
