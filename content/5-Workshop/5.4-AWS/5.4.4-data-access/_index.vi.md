---
title: "Lấy tên tài nguyên và URL của lab"
date: 2026-12-01T00:00:00+07:00
weight: 4
chapter: false
aliases: ["/vi/5-workshop/5.4-aws/5.4.5-data-access/"]
pre: " <b> 5.4.4. </b> "
---

Trong **CloudFormation → Stacks**, chọn stack ứng dụng vừa tạo, rồi chọn **Outputs**. Sao chép các giá trị ở cột **Value**:

| Khóa | Dùng vào đâu? |
| --- | --- |
| **TableName** | Tên bảng DynamoDB để nạp dữ liệu mẫu. |
| **CvBucketName** | Bucket riêng để website lưu CV và logo. |
| **FunctionUrl** | Địa chỉ HTTPS của website bạn vừa triển khai. |
| **ReviewWorkerName**, **ReviewFailureQueueUrl** | Tên worker và URL hàng đợi nhận lỗi, nếu đã bật review bất đồng bộ. |

![Vị trí tab Outputs và tên các khóa](../../../../images/jd-match-cv/workshop/annotated/5-4-3-b-app-stack-outputs.png)

Giữ tab này mở và chuyển đến [5.4.5 — Nạp dữ liệu và mở website]({{< relref "5-Workshop/5.4-AWS/5.4.5-application" >}}).
