---
title: "Chuẩn bị môi trường và đăng nhập"
date: 2026-11-30T00:00:00+07:00
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

### 1. Chuẩn bị mã nguồn

Dùng một checkout riêng cho workshop để không ghi đè môi trường đang phát triển. Revision dưới đây là mốc mã nguồn được báo cáo tham chiếu, không phải gói W62 đã triển khai trước đó.

```powershell
git clone https://github.com/HauTrungThanh/JD-Match-Cv.git JD-Match-Cv-workshop
Set-Location JD-Match-Cv-workshop
git switch --detach 2390f6897a3f830c53497370ea0a9df41a280e0e
git status --short
git rev-parse HEAD
node --version
npm.cmd --version
aws --version
sam --version
```

Node.js cần từ 22.13 trở lên. Nếu thiếu AWS CLI v2 hoặc SAM CLI, cài từ trang chính thức bên dưới. Trên máy dự án có thể nạp PATH bằng `. .\scripts\aws-env.ps1`; công cụ lưu trong Temp có thể đã bị dọn.

**Kết quả kiểm tra phiên bản thực tế (30/11/2026 trên AWS CloudShell):**
```text
commit:  2390f6897a3f830c53497370ea0a9df41a280e0e
git:     2.50.1
node:    v22.14.0 (npm 10.9.2)
aws-cli: 2.41.0
sam-cli: 1.166.2
```

### 2. Đăng nhập bằng phiên tạm thời

Với IAM Identity Center đã được tổ chức cấp, cấu hình profile một lần bằng `aws configure sso --profile jdmatch-deploy`, sau đó chạy:

```powershell
aws sso login --profile jdmatch-deploy
```

Nhập Start URL/Issuer URL, SSO region và permission set trực tiếp ở terminal khi cấu hình. SSO region có thể khác region chạy ứng dụng. Không thay profile sẵn có nếu chưa xác định đúng danh tính.

Máy triển khai được ghi nhận dùng luồng Console tạm thời của AWS CLI, chưa phải SSO. Khi tiếp tục đúng môi trường đó, nạp cấu hình dự án rồi đăng nhập:

```powershell
. .\scripts\aws-env.ps1 -ProjectCredentials
aws login --profile jdmatch-deploy --region ap-southeast-1
```

`aws login` cần phiên bản CLI hỗ trợ luồng sign-in theo tài liệu chính thức. Nếu lệnh không tồn tại, kiểm tra phiên bản và cách xác thực được cấp; không tạo root access key để thay thế.

### 3. Xác minh phạm vi

```powershell
aws sts get-caller-identity --profile jdmatch-deploy --region ap-southeast-1
```

Đối chiếu account và danh tính trong terminal riêng. Trên Console chọn **Asia Pacific (Singapore)**, mở **CloudFormation → Stacks** để phân biệt stack đang có với lab mới. Bản hướng dẫn dùng lab `jd-match-cv-workshop`; không thay tên này bằng stack đang phục vụ người dùng nếu chưa rà kế hoạch cập nhật.

**Ảnh 5.4.1-B — hai stack hiện có tại Singapore, chụp 30/11/2026.**

1. Mở **CloudFormation**, chọn region **Asia Pacific (Singapore)**.
2. Chọn **Stacks**, giữ bộ lọc **Active**. Lần thu có `jd-match-cv-demo` và `jd-match-cv-artifacts`.
3. Đối chiếu tên trước khi mở stack; đây là môi trường đã có, không phải lần tạo lab mới.

![Danh sách stack hiện có / Existing stacks](../../../../images/jd-match-cv/e2e-2026-11-30/50-stack-list.jpg)

**Kết quả cần kiểm tra:** đúng revision, đủ công cụ, phiên hợp lệ, quyền triển khai đã cấp và phạm vi/ngân sách lab được xác nhận. Chưa tạo tài nguyên ở bước này.

### Tài liệu tham khảo

- [Cài AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [Cài AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html)
- [Cấu hình IAM Identity Center](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)
- [Đăng nhập AWS CLI bằng phiên Console](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)
