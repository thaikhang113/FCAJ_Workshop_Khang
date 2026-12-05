---
title: "Clone, build và chạy local"
date: 2026-12-01T00:00:00+07:00
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

### 1. Tạo thư mục và clone

Mở **PowerShell**. Chạy từng dòng. Có thể đổi **$HOME\workshops** thành thư mục có quyền ghi, như **D:\FCJ**. Mốc commit bên dưới là bản công khai dùng xuyên suốt workshop.

```powershell
New-Item -ItemType Directory -Path "$HOME\workshops" -Force
```

```powershell
Set-Location "$HOME\workshops"
```

```powershell
git clone https://github.com/HauTrungThanh/Match-JD-CV.git
```

```powershell
Set-Location Match-JD-CV
```

```powershell
git switch --detach 0dd11ef787d884475cca59b8dee3d38e0ce78331
```

```powershell
git rev-parse HEAD
```

### 2. Cài thư viện và chạy demo

Đứng trong **Match-JD-CV**, cạnh **package.json**:

```powershell
npm.cmd ci --ignore-scripts
```

```powershell
npm.cmd run demo
```

Đợi PowerShell in địa chỉ [http://127.0.0.1:4175/](http://127.0.0.1:4175/). Giữ cửa sổ đó mở rồi mở địa chỉ trong trình duyệt. Chọn **Việc làm** để xem tin mẫu.

### 3. Đăng nhập vào bản demo

Trên website local, bấm **Đăng nhập** ở góc trên bên phải. Bên dưới form, tìm **Đăng nhập nhanh bản demo**, rồi chọn **Ứng viên demo** hoặc **Nhà tuyển dụng demo**. Cách này không cần mở tệp hoặc gõ mật khẩu.

Nếu muốn đăng nhập bằng form, mở **File Explorer → thư mục Match-JD-CV bạn vừa clone → .local → demo-ui**. Nếu clone vào **D:\FCJ**, đường dẫn là **D:\FCJ\Match-JD-CV\.local\demo-ui**.

| Tệp | Tài khoản |
| --- | --- |
| **candidate-access.txt** | Ứng viên demo |
| **admin-access.txt** | Nhà tuyển dụng demo |

Trong mỗi tệp, dòng đầu là email, dòng thứ hai là mật khẩu. Lệnh **npm.cmd run demo** tự tạo thư mục và các tệp trên máy bạn khi khởi động lần đầu. Chúng không có sẵn trong bản clone và không cần cài ChatGPT. Nếu chưa thấy thư mục hoặc nút đăng nhập nhanh, kiểm tra bạn đang ở đúng thư mục chứa **package.json**, demo đã khởi động thành công và trình duyệt đang mở đúng cổng **4175**.

### 4. Chuyển sang AWS

Ấn **Ctrl+C** để dừng demo. Giữ nguyên thư mục **Match-JD-CV** và sang [5.4 — Triển khai website lên AWS]({{< relref "5-Workshop/5.4-AWS" >}}). Bạn sẽ build lại từ cùng source và tạo dữ liệu mẫu riêng trên AWS.
