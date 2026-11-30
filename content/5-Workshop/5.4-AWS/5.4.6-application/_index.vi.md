---
title: "Khởi tạo lab và mở website"
date: 2026-11-30T00:00:00+07:00
weight: 6
chapter: false
pre: " <b> 5.4.6. </b> "
---

### 1. Khởi tạo dữ liệu cho lab mới

`AdminEmail` trong template không tự tạo tài khoản với mật khẩu. Một lab trống cần seed trước khi nghiệm thu API. Chỉ chạy bước ghi dữ liệu này trên bảng/bucket lab riêng đã duyệt; môi trường đã seed không cần chạy lại.

Lấy đúng `TableName` và `CvBucketName` từ Outputs. Ví dụ dưới dùng tên bảng lab; thay `YOUR_APPROVED_CV_BUCKET` bằng output bucket thật trước khi chạy:

```powershell
$env:AWS_PROFILE = 'jdmatch-deploy'
$env:AWS_REGION = 'ap-southeast-1'
node scripts/seed-aws.mjs --table jd-match-cv-workshop --bucket YOUR_APPROVED_CV_BUCKET --admin-email hr.admin@jdmatch.example --seed-demo
```

Seed tạo dữ liệu giả và mật khẩu web ngẫu nhiên trong file local được bảo vệ. Không đưa file truy cập vào Git, chat hoặc ảnh báo cáo. Chạy lại seed không đặt lại mật khẩu account đã tồn tại; nếu mất file truy cập, dùng quy trình khôi phục riêng. Không nhập mật khẩu AWS vào form ứng dụng.

**Ảnh 5.4.6-A — catalogue production, chụp thật 30/11/2026.** Lần thu này dùng môi trường đã có dữ liệu, không chạy lại seed.

1. Mở Function URL của stack. Trang chủ giới thiệu luồng đăng JD, nộp CV và HR duyệt hồ sơ.

![Trang chủ JD Match CV trên production](../../../../images/jd-match-cv/e2e-2026-11-30/01-public-home.jpg)

2. Bấm **Việc làm** trên thanh điều hướng. Chờ danh sách tải xong; lần quan sát ghi nhận tổng **54 vị trí**.
3. Nhập từ khóa vào **Tìm việc làm**, hoặc chọn **Vị trí tuyển dụng**, **Địa điểm**, **Kinh nghiệm yêu cầu**. Chọn một tin để mở chi tiết. Lần E2E sử dụng **Frontend Developer Intern / Mạch số Studio**.

![Bộ lọc và danh sách việc làm đã tải trên production](../../../../images/jd-match-cv/e2e-2026-11-30/02-public-jobs.jpg)

### 2. Xác minh API Lambda và Function URL

1. Từ **CloudFormation → Resources → ApiFunction**, mở Lambda.
2. Kiểm tra runtime Node.js 22, architecture x86_64, memory 512 MB, timeout 30 giây và update status thành công.
3. Trong **Configuration → Function URL**, đối chiếu URL với output `FunctionUrl`.
4. Kiểm tra handler là `backend/lambda.handler`. Frontend build và API cùng nằm trong gói của function này.
5. Mở URL bằng trình duyệt; vào trang việc làm, công ty và một JD.

**Ảnh 5.4.6-B — cấu hình API và Function URL thực tế.**

1. Trong Lambda `jd-match-cv-demo-api`, chọn **Code → Runtime settings**: Node.js **22.x**, handler `backend/lambda.handler`, **x86_64**.
2. Chọn **Configuration → General configuration**: **512 MB**, timeout **30 giây**.
3. Chọn **Function URL**: URL trùng website đã mở ở bước 1, Auth type **NONE**. Quyền nghiệp vụ vẫn do backend kiểm tra. Không mở Environment variables.

![API runtime và handler / API runtime and handler](../../../../images/jd-match-cv/e2e-2026-11-30/32-api-runtime.jpg)

![API memory và timeout / API memory and timeout](../../../../images/jd-match-cv/e2e-2026-11-30/33-api-general-configuration.jpg)

![Function URL cùng origin / Same-origin Function URL](../../../../images/jd-match-cv/e2e-2026-11-30/34-api-function-url.jpg)

### 3. Kiểm tra truy cập công khai

Khách được xem việc làm và công ty. Các endpoint GET `/api/jobs` và `/api/companies` trả dữ liệu công khai; API hồ sơ, CV, đơn và HR cần phiên phù hợp. Dùng cửa sổ riêng tư truy cập `/api/profile` hoặc `/api/admin/jobs` khi chưa đăng nhập: kết quả cần kiểm tra là HTTP 401, không có dữ liệu riêng tư.

`AuthType: NONE` công khai Function URL ở lớp AWS; backend vẫn chịu trách nhiệm kiểm tra phiên và quyền. Không đổi sang public bucket hoặc tắt auth backend để demo. Nút đăng nhập nhanh local không phải cơ chế đăng nhập trên AWS. Email quên mật khẩu chưa hoạt động nếu chưa cấu hình nhà cung cấp email.

**Kết quả quan sát 30/11/2026:** trang chủ, catalogue và chi tiết JD hoạt động trên production; khách bấm ứng tuyển được chuyển tới đăng nhập. [Ca ứng viên có ảnh từng bước]({{< relref "5-Workshop/5.4-AWS/5.4.8-end-to-end" >}}) đã nộp một PDF giả thành công. Cấu hình Lambda/Console đã thu ở trên; đối chiếu storage/worker và giới hạn HR được ghi riêng ở 5.4.8.

### Tài liệu tham khảo

- [Lambda Function URLs](https://docs.aws.amazon.com/lambda/latest/dg/urls-configuration.html)
- [Entry point Lambda của dự án](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/backend/lambda.mjs)
- [Script seed của dự án](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/scripts/seed-aws.mjs)
