---
title: "Triển khai website lên AWS"
date: 2026-12-01T00:00:00+07:00
weight: 4
chapter: false
aliases: ["/vi/5-workshop/5.4-aws/5.4.1-preparation/"]
pre: " <b> 5.4. </b> "
---

Dùng **AWS Management Console** để tạo hai stack, tải gói lên S3 và mở website. Các lệnh trên máy chỉ dùng để lấy mã nguồn, chạy local và chuẩn bị gói. Khi cần nạp tin và tài khoản mẫu, mở **AWS CloudShell** ngay trong Console.

### Trước khi bắt đầu: tài khoản và Region

Mở [AWS Management Console](https://console.aws.amazon.com/), đăng nhập vào tài khoản lab được cấp. Kiểm tra tên tài khoản ở góc phải trên cùng. Mở menu Region ngay cạnh đó và chọn **Asia Pacific (Singapore)**, mã **ap-southeast-1**. Console và CloudShell ở các bước sau phải dùng cùng tài khoản và region.

![Menu khu vực trên thanh công cụ AWS Console đang chọn Asia Pacific (Singapore)](../../../images/jd-match-cv/workshop/annotated/5-4-1-console-singapore-region.png)

| Mục | Thao tác | Kết quả |
| --- | --- | --- |
| 5.4.1 | [Build và đóng gói trên máy]({{< relref "5-Workshop/5.4-AWS/5.4.1-package" >}}) | Có ZIP chứa mã Lambda |
| 5.4.2 | [Tạo bucket chứa gói]({{< relref "5-Workshop/5.4-AWS/5.4.2-artifacts" >}}) | Stack artifact đạt CREATE_COMPLETE |
| 5.4.3 | [Tải ZIP và tạo stack website]({{< relref "5-Workshop/5.4-AWS/5.4.3-deploy" >}}) | Stack ứng dụng đạt CREATE_COMPLETE |
| 5.4.4 | [Lấy thông tin trong Outputs]({{< relref "5-Workshop/5.4-AWS/5.4.4-data-access" >}}) | Tên bảng, bucket CV và URL của lab |
| 5.4.5 | [Nạp dữ liệu và mở web]({{< relref "5-Workshop/5.4-AWS/5.4.5-application" >}}) | Website của bạn hiển thị tin mẫu |
| 5.4.6 | [Luồng review CV]({{< relref "5-Workshop/5.4-AWS/5.4.6-worker" >}}) | Worker nối với DynamoDB Streams |
| 5.4.7 | [Chạy ca kiểm thử]({{< relref "5-Workshop/5.4-AWS/5.4.7-end-to-end" >}}) | Ứng viên nộp PDF, HR đổi trạng thái |
| 5.4.8 | [Xử lý lỗi]({{< relref "5-Workshop/5.4-AWS/5.4.8-operations" >}}) | Xem Events và log đúng tài nguyên |

Ảnh hệ thống nhóm minh họa vị trí các mục trên Console. Khi điền tên tài nguyên, lấy giá trị từ stack của bạn.
