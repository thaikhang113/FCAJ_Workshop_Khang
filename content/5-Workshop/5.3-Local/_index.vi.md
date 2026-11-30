---
title: "Triển khai local"
date: 2026-11-30T00:00:00+07:00
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

### Bước 1 — Lấy đúng phiên bản nguồn

Chạy trong thư mục cha trống. Clone tạo thư mục local, không triển khai AWS.

```powershell
git clone https://github.com/HauTrungThanh/JD-Match-Cv.git
cd JD-Match-Cv
git checkout 2390f6897a3f830c53497370ea0a9df41a280e0e
node --version
npm.cmd ci --ignore-scripts
npm.cmd run check
npm.cmd run demo
```

Mở [http://127.0.0.1:4175/](http://127.0.0.1:4175/). Demo tạo dữ liệu/tài khoản giả tại máy nhận; không chép DB/CV tác giả và không chứng minh phân quyền cloud. Kết quả kiểm tra tại phiên bản này gồm 77 tests thành công.

### Bước 2 — Xem công khai

Thử tìm kiếm, lọc địa điểm/kinh nghiệm, phân trang và chi tiết công ty. Mở cùng JD từ card và kiểm tra ngày đăng/hạn nộp nhất quán. Payload công khai không được có rubric hoặc dữ liệu ứng viên.

### Bước 3 — Luồng ứng viên

Dùng ứng viên demo local. Xem hồ sơ trước khi sửa; kiểm tra CV library riêng và gợi ý việc mặc định tắt. Nộp PDF giả vào JD, ghi application ID và kiểm tra snapshot JD/trạng thái. Upload thành công không chứng minh CV đúng sự thật hoặc mô hình semantic chính xác.

### Bước 4 — Luồng HR

Chuyển HR demo local. Lọc danh sách tin dài, mở đơn, xem thông tin hồ sơ được phép và CV của chính đơn đó. Chuyển trạng thái tiến tới; quay về mốc cũ phải bị chặn. Tài khoản thật giữ company scope; demo nhiều tin không phải policy production.

### Bước 5 — Lưu bằng chứng thật

Ghi phiên bản mã nguồn, Node.js, thời gian chạy, kích thước PDF giả và kết quả từng bước. Lưu ảnh giao diện và log kiểm tra sau khi thực hiện, loại bỏ dữ liệu cá nhân trước khi chia sẻ.

### Xử lý sự cố

| Triệu chứng | Kiểm tra |
|---|---|
| Lỗi Node SQLite/module | Dùng Node >=22.13 và lockfile đã pin. |
| Cổng bị chiếm | Xác minh process trước khi dừng; npm start hỗ trợ --port theo README. |
| Cloud không có nút demo | Đúng thiết kế: shortcut bị tắt, dùng account được phép. |
| PDF không có chữ đọc được | Scan/mã hóa/tệp lỗi cần xem thủ công; chưa có OCR. |
| Cloud vẫn UI cũ | R54/R55 mới chỉ local theo biên bản, không tự đồng bộ. |

### Tài liệu tham khảo

- [README đã pin](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/README.md)
- [Biên bản UI R55](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/verification/2026-11-30-r55-ui.md)
