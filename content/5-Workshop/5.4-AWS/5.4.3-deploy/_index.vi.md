---
title: "Tạo stack website từ SAM template"
date: 2026-12-01T00:00:00+07:00
weight: 3
chapter: false
aliases: ["/vi/5-workshop/5.4-aws/5.4.4-deploy/"]
pre: " <b> 5.4.3. </b> "
---

### 1. Tải gói triển khai lên bucket artifact

Trong AWS Console, mở **S3 → Buckets**. Chọn bucket có tên ở giá trị **ArtifactBucketName** đã lấy trong [5.4.2]({{< relref "5-Workshop/5.4-AWS/5.4.2-artifacts" >}}). Tên bucket do CloudFormation tạo nên sẽ khác ví dụ trong ảnh.

![1. Chọn bucket tương ứng với ArtifactBucketName](../../../../images/jd-match-cv/workshop/annotated/5-4-3-1-select-artifact-bucket.png)

Mở bucket đó, chọn tab **Objects**, rồi bấm **Upload** ở góc trên bên phải.

![2. Mở trang tải tệp từ tab Objects](../../../../images/jd-match-cv/workshop/annotated/5-4-3-2-open-upload.png)

Tại trang **Upload**, bấm **Add files** để mở cửa sổ chọn tệp.

![3. Chọn Add files trên trang Upload](../../../../images/jd-match-cv/workshop/annotated/5-4-3-3-add-files.png)

Trong cửa sổ chọn tệp, mở **Match-JD-CV → .aws-build** và chọn **jd-match-cv-lambda.zip**. Trở lại trang **Upload**, kiểm tra **Destination** là bucket artifact vừa chọn, rồi bấm **Upload** ở góc dưới bên phải.

![4. Kiểm tra tệp ZIP và nơi nhận trước khi tải lên](../../../../images/jd-match-cv/workshop/annotated/5-4-3-4-confirm-and-upload-zip.png)

Chờ thông báo **Upload succeeded**. Xác nhận có **1 file, 23.1 MB (100.00%)** và **0 files failed**, rồi bấm **Close** để quay lại bucket.

![5. Xác nhận tải lên thành công rồi đóng trang trạng thái](../../../../images/jd-match-cv/workshop/annotated/5-4-3-5-upload-succeeded.png)

Trong tab **Objects**, xác nhận danh sách có **jd-match-cv-lambda.zip**. Bấm tên tệp để mở chi tiết.

![6. Mở tệp ZIP trong danh sách Objects](../../../../images/jd-match-cv/workshop/annotated/5-4-3-6-open-uploaded-zip.png)

Trên trang chi tiết tệp ZIP, bấm **Copy S3 URI** để sao chép URI. Dùng URI này cho cả hai dòng **CodeUri** ở bước 2; không dùng **Object URL**.

![7. Nút Copy S3 URI và giá trị S3 URI trên trang chi tiết tệp](../../../../images/jd-match-cv/workshop/annotated/5-4-3-7-copy-s3-uri.png)

### 2. Dán S3 URI vào template

Trong File Explorer, mở **Match-JD-CV → infra**. Mở **template.yaml** bằng Notepad hoặc VS Code, rồi lưu bản sao cùng thư mục với tên **template.console.yaml**. Nếu dùng Notepad, chọn **Save as type: All files** để tệp không bị thêm đuôi **.txt**.

Dùng S3 URI đã sao chép ở bước 1. Trong **template.console.yaml**, tìm **ApiFunction → Properties → CodeUri** và thay giá trị hiện có bằng URI đã sao chép. Giữ nguyên **CodeUri:** và khoảng trắng đầu dòng.

![1. Dán S3 URI vào CodeUri của ApiFunction](../../../../images/jd-match-cv/workshop/annotated/5-4-3-2a-api-function-codeuri.png)

Làm tương tự với **ReviewWorker → Properties → CodeUri**, dùng cùng S3 URI đã sao chép ở bước 1. Giữ nguyên **CodeUri:** và khoảng trắng đầu dòng, rồi lưu **template.console.yaml**.

![2. Dán cùng S3 URI vào CodeUri của ReviewWorker](../../../../images/jd-match-cv/workshop/annotated/5-4-3-2b-review-worker-codeuri.png)

### 3. Tạo stack website

Mở **CloudFormation → Stacks → Create stack → With new resources (standard)**.

![Nút Create stack trên thanh thao tác phía trên](../../../../images/jd-match-cv/workshop/annotated/5-4-3-create-stack-menu.png)

1. Trên màn hình **Create stack**, chọn **Choose an existing template**, rồi chọn **Upload a template file**. Bấm **Choose file**, mở **Match-JD-CV → infra** và chọn **template.console.yaml** đã lưu ở mục 2. Kiểm tra tên tệp rồi bấm **Next**.

   ![Các thao tác chọn và tải template.console.yaml trong CloudFormation](../../../../images/jd-match-cv/workshop/annotated/5-4-3-stack-upload-template.png)

2. Tại **Specify stack details**, nhập **jd-match-cv-demo** vào ô **Stack name** của stack ứng dụng:

   ```text
   jd-match-cv-demo
   ```

   Nếu tên stack hoặc tên bảng đã được dùng, chọn tên riêng, ví dụ **jd-match-cv-demo-thuchanh01**, và nhập cùng tên đó vào **TableName**. Điền các tham số dưới đây rồi bấm **Next**.

   | Tham số | Giá trị cần nhập |
   | --- | --- |
   | **TableName** | Cùng tên stack ứng dụng, ví dụ **jd-match-cv-demo**. |
   | **AdminEmail** | **hr.admin@jdmatch.example**, hoặc email HR mẫu bạn chọn. Ghi lại để dùng ở [5.4.5]({{< relref "5-Workshop/5.4-AWS/5.4.5-application" >}}). |
   | **EnableAsyncReview** | Chọn **true** để tạo worker, stream, hàng đợi lỗi và alarm. |
   | **CvBucketName** | Để trống để CloudFormation tự đặt tên bucket CV. |
   | Tham số khác | Giữ mặc định. |

   ![Tên stack, các ô tham số và nút Next trên Specify stack details](../../../../images/jd-match-cv/workshop/annotated/5-4-3-stack-details.png)

3. Trên **Configure stack options**, giữ mặc định cho các tùy chọn khác và kéo xuống **Capabilities and transforms**. Đánh dấu **cả ba ô xác nhận**: tạo tài nguyên IAM, tạo tài nguyên IAM có tên tùy chỉnh và **CAPABILITY_AUTO_EXPAND**. Sau đó bấm **Next**.

   ![Đánh dấu cả ba ô Capabilities and transforms rồi bấm Next](../../../../images/jd-match-cv/workshop/annotated/5-4-3-stack-capabilities.png)

4. Ở **Review and create**, kiểm tra **Template is ready**, tên stack và các tham số đã nhập.

   ![Kiểm tra trạng thái template và tên stack trước khi gửi](../../../../images/jd-match-cv/workshop/annotated/5-4-3-stack-review.png)

   Ghi riêng tên bucket S3 và khóa đối tượng của **template.console.yaml** từ **Template URL** để dọn lab ở mục 5.6. Sau đó kéo xuống cuối trang và bấm **Submit**.

5. Đợi trạng thái của **stack ứng dụng vừa tạo** chuyển sang **CREATE_COMPLETE**.

Tiếp theo: [5.4.4 — Lấy thông tin trong Outputs]({{< relref "5-Workshop/5.4-AWS/5.4.4-data-access" >}}).
