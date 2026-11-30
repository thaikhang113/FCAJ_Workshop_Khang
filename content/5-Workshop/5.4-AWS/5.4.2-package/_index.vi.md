---
title: "Kiểm tra và đóng gói ứng dụng"
date: 2026-11-30T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
---

### 1. Chạy kiểm tra local

Tại gốc checkout ứng dụng, chạy lần lượt; dừng nếu một lệnh lỗi:

```powershell
npm.cmd ci
npm.cmd run check
npm.cmd run check:security
```

`check` gồm ESLint, TypeScript, test Node.js và build Vite. `check:security` kiểm tra một số mẫu rủi ro trong source, không thay thế kiểm thử bảo mật toàn diện. Lưu ngày, commit, số test và kết quả thực tế; không lấy 77 tests của lần ghi nhận trước làm kết quả chạy mới.

**Kết quả chạy kiểm tra thực tế (30/11/2026, commit `2390f68`):**
```text
eslint (--max-warnings=0): PASS (0 errors, 0 warnings)
tsc --noEmit:              PASS
node --test:               77/77 passed, 0 failed
vite build + compress:     PASS (dist/index.html + Brotli/gzip)
check:security:            PASS (checked: 373, findings: [])
```

### 2. Tạo gói Lambda

```powershell
npm.cmd run package:aws
sam validate --lint --template-file infra/template.yaml --region ap-southeast-1
```

Script `scripts/package-aws.mjs` tạo `.aws-build` từ danh sách module runtime, thư mục `dist` và dependency cần chạy. Đây là cách đóng gói hiện có; không tự chuyển sang quy trình `sam build` khác khi chưa đối chiếu cấu trúc.

| Thành phần trong gói | Mục đích |
| --- | --- |
| `dist/index.html`, `dist/assets` | Frontend React đã build |
| `backend/lambda.mjs` | Entry point của API Lambda |
| `backend/review-worker.mjs` | Entry point của worker |
| Backend/shared runtime modules | API, quyền, lưu trữ, parser và business logic |
| Runtime dependencies | Thư viện AWS SDK và xử lý tài liệu |

Đối chiếu `CodeUri: ../.aws-build/` trong template. Kiểm tra gói không có `.local`, SQLite, CV thật, credential hoặc file truy cập demo. Không mở các file chứa bí mật để chụp ảnh.

**Kết quả đóng gói thực tế (`Node v22.14.0` / `npm 10.9.2`, 30/11/2026):**
```text
AWS artifact ready: .aws-build
Top-level entries: backend, dist, node_modules, package-lock.json, package.json, shared
Production dependencies: 40 packages, 0 vulnerabilities
```

### 3. Ghi nhận trước upload

Lưu revision, thời gian build và manifest/hash của gói nếu có trong quy trình triển khai. Hai Lambda dùng chung CodeUri nhưng handler khác nhau. Hash của gói mới chỉ được đối chiếu với AWS sau triển khai; không mặc định khớp lần W62.

**Kết quả cần kiểm tra:** các lệnh đạt, frontend tồn tại, entry point đúng và template hợp lệ. Kiểm tra local chưa chứng minh quyền IAM, trigger hoặc luồng CV trên AWS hoạt động.

### Tài liệu tham khảo

- [Script đóng gói của dự án](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/scripts/package-aws.mjs)
- [SAM validate](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-validate.html)
