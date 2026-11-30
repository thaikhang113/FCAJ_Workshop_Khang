---
title: "Chuẩn bị bucket artifact"
date: 2026-11-30T00:00:00+07:00
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
---

### 1. Phân biệt hai loại bucket

Bucket artifact chứa gói triển khai và template do SAM upload. Bucket CV/logo chứa dữ liệu ứng dụng. Hai bucket có quyền và vòng đời khác nhau; không dùng bucket CV để chứa gói triển khai.

Nếu môi trường đã có artifact bucket được phê duyệt trong cùng region, kiểm tra và tái sử dụng thay vì tạo mới. Lệnh dưới chỉ dành cho **lab mới đã duyệt**; nó tạo tài nguyên có thể phát sinh phí:

```powershell
aws cloudformation deploy --template-file infra/artifacts.yaml --stack-name jd-match-cv-workshop-artifacts --region ap-southeast-1 --profile jdmatch-deploy
```

### 2. Theo dõi CloudFormation

1. Mở **CloudFormation → Stacks → jd-match-cv-workshop-artifacts** tại Singapore.
2. Trong **Events**, kiểm tra kết quả tạo stack; nếu thất bại, đọc lý do trước khi thử lại.
3. Trong **Resources**, tìm logical ID `ArtifactBucket` và mở bucket từ physical ID.
4. Trong **Outputs**, lưu giá trị `ArtifactBucketName` để chọn ở bước SAM deploy.

**Ảnh 5.4.3-A — stack artifact đã có, chụp 30/11/2026.**

1. Chọn `jd-match-cv-artifacts` trong **CloudFormation → Stacks**.
2. Tab **Stack info** hiển thị `CREATE_COMPLETE`.
3. Chọn **Outputs**, ghi `ArtifactBucketName = jd-match-cv-artifacts-artifactbucket-sqs4pf02mhog`. Đây là bucket gói triển khai, không phải bucket CV. Ảnh Resources riêng chưa thu.

![Trạng thái stack artifact / Artifact stack status](../../../../images/jd-match-cv/e2e-2026-11-30/51-artifact-stack-overview.jpg)

![Output bucket artifact / Artifact bucket output](../../../../images/jd-match-cv/e2e-2026-11-30/annotated/52-artifact-stack-output-annotated.jpg)

### 3. Kiểm tra thuộc tính S3

Mở **S3 → bucket artifact → Permissions / Properties / Management** và đối chiếu:

| Thuộc tính | Giá trị trong `infra/artifacts.yaml` |
| --- | --- |
| Block Public Access | Bốn thiết lập bật |
| Object Ownership | Bucket owner enforced |
| Default encryption | SSE-S3, AES256 |
| Bucket policy | Từ chối request không dùng TLS |
| Lifecycle | Expire object sau 30 ngày; abort multipart upload chưa hoàn tất sau 1 ngày |
| CloudFormation policy | `DeletionPolicy: Retain`, `UpdateReplacePolicy: Retain` |

**Ảnh 5.4.3-B — thuộc tính bucket artifact thực tế.**

1. Mở bucket từ Output, chọn **Permissions**; **Block all public access** đang **On**.
2. Chọn **Properties → Default encryption**; ghi nhận **SSE-S3**.
3. Chọn **Management → Lifecycle rules**, mở rule đang bật. Object hết hạn sau **30 ngày**; multipart chưa hoàn tất được dọn sau **1 ngày**. Không sửa rule khi thu ảnh.

![Artifact: chặn public / Artifact public access block](../../../../images/jd-match-cv/e2e-2026-11-30/41-artifact-public-access.jpg)

![Artifact: mã hóa / Artifact encryption](../../../../images/jd-match-cv/e2e-2026-11-30/42-artifact-encryption.jpg)

![Artifact: lifecycle 30 ngày / Artifact lifecycle](../../../../images/jd-match-cv/e2e-2026-11-30/40-artifact-lifecycle.jpg)

**Kết quả cần kiểm tra:** bucket đúng account/region, không public, có lifecycle và output để SAM sử dụng. Retain nghĩa là xóa stack artifact có thể vẫn giữ bucket và dữ liệu tính phí. Lifecycle cũng có thể xóa gói rollback cũ; ghi rõ thời gian cần giữ trước khi cập nhật hệ thống.

### Tài liệu tham khảo

- [Template artifact của dự án](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/infra/artifacts.yaml)
- [S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
