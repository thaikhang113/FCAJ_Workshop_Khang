---
title: "Tạo stack và bucket artifact"
date: 2026-12-02T00:00:00+07:00
weight: 2
chapter: false
aliases: ["/vi/5-workshop/5.4-aws/5.4.3-artifacts/"]
pre: " <b> 5.4.2. </b> "
---

### 1. Tạo stack artifact bằng CloudFormation Console

Stack artifact tạo bucket S3 chứa tệp ZIP triển khai. CloudFormation tự tạo bucket từ template **artifacts.yaml** và cấp tên cho bucket.

Mở [AWS Management Console](https://console.aws.amazon.com/), chọn Region **Asia Pacific (Singapore)**, rồi tìm **CloudFormation** bằng ô tìm kiếm trên thanh công cụ.

![Chọn dịch vụ CloudFormation](../../../../images/jd-match-cv/workshop/annotated/5-4-4-1-cloudformation-search.png)

Trong **CloudFormation**, chọn **Stacks** ở menu trái. Bấm **Create stack** ở góc trên bên phải rồi chọn **With new resources (standard)**.

![Nút Create stack ở góc trên bên phải trang Stacks](../../../../images/jd-match-cv/workshop/annotated/5-4-1-open-create-stack.png)

Chọn **Choose an existing template (1) → Upload a template file (2)**.

![(1) Chọn template có sẵn; (2) chọn tải tệp template](../../../../images/jd-match-cv/workshop/annotated/5-4-1-choose-stack-template.png)

Bấm **Choose file (3)**. Trong cửa sổ chọn tệp của Windows, vào nơi bạn đã lưu mã nguồn, mở lần lượt **Match-JD-CV → infra**, chọn **artifacts.yaml** rồi bấm **Open**. Nếu cửa sổ đang mở đúng thư mục **Match-JD-CV**, bạn có thể dán đường dẫn tương đối sau vào ô **File name**:

```text
infra\artifacts.yaml
```

![(3) Bấm Choose file để mở cửa sổ chọn tệp](../../../../images/jd-match-cv/workshop/annotated/5-4-1-upload-artifacts-template.png)

Khi CloudFormation hiển thị tên tệp **artifacts.yaml**, bấm **Next (4)** ở góc dưới bên phải.

![CloudFormation đã nhận artifacts.yaml; bấm Next (4) để sang màn nhập tên stack](../../../../images/jd-match-cv/workshop/annotated/5-4-1-artifacts-template-selected.png)

Tại **Specify stack details**, ở phần **Provide a stack name**, nhập **jd-match-cv-artifacts** vào ô **Stack name**:

```text
jd-match-cv-artifacts
```

Nếu tên **jd-match-cv-artifacts** đã được dùng, thêm hậu tố riêng, ví dụ **jd-match-cv-artifacts-thuchanh01**, rồi dùng tên đó ở các bước sau.

Ở phần **Parameters**, không cần nhập thêm vì tệp **artifacts.yaml** không có tham số. Bấm **Next** ở góc dưới bên phải.

![Ô Stack name và nút Next trên màn Specify stack details](../../../../images/jd-match-cv/workshop/annotated/5-4-1-specify-stack-name.png)

Tại **Configure stack options**, giữ nguyên các tùy chọn mặc định cho stack artifact.

![Mục Configure stack options đang mở trong thanh bên trái](../../../../images/jd-match-cv/workshop/annotated/5-4-1-configure-stack-options.png)

Kéo xuống cuối trang **Configure stack options** rồi bấm **Next** ở góc dưới bên phải để sang **Review and create**.

![Nút Next ở góc dưới bên phải của Configure stack options](../../../../images/jd-match-cv/workshop/annotated/5-4-1-configure-stack-options-next.png)

Tại **Review and create**, kiểm tra đuôi **Template → Template URL** là **artifacts.yaml**. Trong **Provide a stack name**, kiểm tra **Stack name** là **jd-match-cv-artifacts** hoặc tên có hậu tố bạn đã nhập.

Ghi riêng tên bucket S3 và khóa đối tượng (đường dẫn đầy đủ trong bucket) từ **Template URL** để tìm lại đúng tệp khi dọn lab ở mục 5.6.

![Màn Review and create: đuôi artifacts.yaml trong Template URL và tên stack trong Provide a stack name](../../../../images/jd-match-cv/workshop/annotated/5-4-2-review-artifact-stack.png)

Khi cả hai thông tin đã đúng, kéo xuống cuối trang **Review and create** và bấm **Submit** ở góc dưới bên phải để tạo stack và bucket.

### 2. Lấy tên bucket do stack tạo

Trong **CloudFormation → Stacks**, tìm dòng **jd-match-cv-artifacts** (hoặc tên có hậu tố bạn đã chọn), rồi bấm tên stack để mở. Ban đầu, trạng thái có thể là **CREATE_IN_PROGRESS**.

![Dòng stack jd-match-cv-artifacts đang được tạo trong CloudFormation → Stacks](../../../../images/jd-match-cv/workshop/annotated/5-4-2-artifact-stack-in-progress.png)

Trong trang chi tiết stack, chọn tab **Events**. Chờ sự kiện có **Logical ID** là tên stack chuyển sang **CREATE_COMPLETE**. Ảnh dưới cho thấy vị trí tab và trạng thái cần kiểm tra.

![Tab Events và trạng thái CREATE_COMPLETE của stack jd-match-cv-artifacts](../../../../images/jd-match-cv/workshop/annotated/5-4-2-artifact-stack-events-complete.png)

Nếu stack không tạo được, mở sự kiện lỗi đầu tiên và xem **Status reason**.

Chọn tab **Outputs** của stack đó. Tìm dòng có khóa **ArtifactBucketName** và sao chép cột **Value** để dùng khi tải tệp ZIP lên S3 ở bước sau.

![Tab Outputs và khóa ArtifactBucketName](../../../../images/jd-match-cv/workshop/annotated/5-4-3-artifact-output-key.png)

Tiếp theo: [5.4.3 — Tải gói và tạo stack website]({{< relref "5-Workshop/5.4-AWS/5.4.3-deploy" >}}).
