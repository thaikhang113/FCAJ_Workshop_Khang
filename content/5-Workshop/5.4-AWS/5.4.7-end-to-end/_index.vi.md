---
title: "Kiểm thử website vừa triển khai"
date: 2026-11-30T00:00:00+07:00
weight: 7
chapter: false
aliases: ["/vi/5-workshop/5.4-aws/5.4.8-end-to-end/"]
pre: " <b> 5.4.7. </b> "
---

Mở **FunctionUrl của lab** và chuẩn bị **cv-mau.pdf**. Các ảnh minh họa lấy từ website của nhóm; tên nút hoặc vị trí có thể hơi khác với commit bài thực hành.

### 1. Ứng viên tải CV và nộp đơn

Mở **Việc làm**, tìm **Frontend Developer Intern — Mạch số Studio**. Khi chưa đăng nhập, chọn **Đăng nhập để ứng tuyển**.

![Vị trí nút đăng nhập để ứng tuyển](../../../../images/jd-match-cv/workshop/annotated/5-4-8-p01-job-listing.png)

Trong form, điền email và mật khẩu **candidate** ở [5.4.5]({{< relref "5-Workshop/5.4-AWS/5.4.5-application" >}}) (1), rồi bấm **Đăng nhập** (2).

![Điền thông tin đăng nhập rồi bấm Đăng nhập](../../../../images/jd-match-cv/workshop/annotated/5-4-8-sign-in-flow.png)

Nếu cần tài khoản khác, bấm **Đăng ký** ở cuối form. Nhập họ tên, email và mật khẩu (1), rồi chọn **Tạo tài khoản** (2).

![Điền form rồi tạo tài khoản ứng viên](../../../../images/jd-match-cv/workshop/annotated/5-4-8-register-flow.png)

Bấm ảnh đại diện trên thanh trên cùng để mở **Hồ sơ cá nhân**.

![Vị trí ảnh đại diện trên thanh trên cùng để mở hồ sơ cá nhân](../../../../images/jd-match-cv/workshop/annotated/5-4-7-open-candidate-profile.png)

Trong **Thư viện CV**, chọn **Thêm CV PDF hoặc DOCX**, rồi chọn **cv-mau.pdf** trên máy. Khi thấy tên tệp trong danh sách, có thể mở PDF bằng trình xem PDF của trình duyệt qua **Xem CV** nếu giao diện có nút này.

![Vị trí Thư viện CV trong hồ sơ cá nhân](../../../../images/jd-match-cv/workshop/annotated/5-4-8-p03-cv-library-context.png)

Quay lại tin tuyển dụng. Cuộn tới **Ứng tuyển vị trí này**, chọn CV đã tải, rồi bấm **Nộp CV**.

![Chọn CV rồi nộp hồ sơ](../../../../images/jd-match-cv/workshop/annotated/5-4-8-p07-select-cv-context.png)

Kiểm tra thông báo **Hồ sơ đã nộp**, sau đó mở **Đơn đã nộp** và tìm đúng vị trí. Ghi lại giờ nộp để đối chiếu khi cần.

![Kết quả nộp hồ sơ](../../../../images/jd-match-cv/workshop/annotated/5-4-8-p08-application-submitted-context.png)

### 2. HR mở đúng đơn và cập nhật trạng thái

Mở cửa sổ riêng tư, vào cùng **FunctionUrl** và đăng nhập bằng **recruiter** ở [5.4.5]({{< relref "5-Workshop/5.4-AWS/5.4.5-application" >}}). Chọn **Quản lý tuyển dụng** trên thanh trên cùng. Chọn đúng tin bên trái, rồi mở hồ sơ mới trong **Bảng xếp hạng**. Nếu cần thử HR riêng của công ty, từ **Quản lý HR** của tin, nhập email thử, bấm **Mời HR** rồi mở liên kết mời ở phiên riêng để tạo tài khoản.

![Thanh công cụ, danh sách tin và bảng xếp hạng](../../../../images/jd-match-cv/workshop/annotated/5-4-8-p10-hr-company-queue-context.png)

Nút **Tiêu chí JD** ở thanh trên cùng của khu vực tuyển dụng. Nếu hồ sơ còn báo **Đang phân tích CV**, chọn **Tải lại hồ sơ** sau một lúc. Cần thấy có kết quả đánh giá hoặc thông báo yêu cầu xem thủ công. Có thể chọn **Tải CV gốc** trong cột chi tiết để đối chiếu.

![Vị trí nút Tiêu chí JD](../../../../images/jd-match-cv/workshop/annotated/5-4-8-p11-hr-rubric-context.png)

Trong **Chi tiết hồ sơ**, cuộn qua **Tải CV gốc** tới **Trạng thái tuyển dụng** rồi chọn **Đang xem xét**.

![Vị trí thanh trạng thái trong bố cục HR](../../../../images/jd-match-cv/workshop/annotated/5-4-8-p12-hr-status-context.png)

Cuộn qua phần ghi chú, mở **Lịch sử trạng thái** và tìm dòng tương ứng với mốc mới.

![Vị trí lịch sử trạng thái trên một hồ sơ minh họa khác](../../../../images/jd-match-cv/workshop/annotated/5-4-8-p12-hr-status-history-example.png)

### 3. Kiểm tra ứng viên nhận được cập nhật

Quay lại cửa sổ ứng viên, tải lại **Đơn đã nộp**, rồi kiểm tra tin vừa ứng tuyển mang trạng thái **Đang xem xét**. Bước này xác nhận hai vai trò đang thao tác trên cùng dữ liệu lab. Nếu review vẫn chờ, xem [5.4.8 — Xử lý sự cố]({{< relref "5-Workshop/5.4-AWS/5.4.8-operations" >}}).

![Kết quả Đang xem xét ở thông báo và thanh trạng thái ứng viên](../../../../images/jd-match-cv/workshop/annotated/5-4-8-candidate-status-result.png)
