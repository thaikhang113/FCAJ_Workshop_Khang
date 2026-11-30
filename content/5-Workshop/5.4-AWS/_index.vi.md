---
title: "Hướng dẫn triển khai AWS"
date: 2026-11-30T00:00:00+07:00
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

### Mục tiêu

Triển khai JD Match CV từ mã nguồn tới một website HTTPS trên AWS, sau đó đối chiếu luồng khách xem tin, ứng viên nộp CV và HR xử lý đơn. Mỗi trang con nêu thao tác, cấu hình, kết quả cần kiểm tra và vị trí bổ sung ảnh minh chứng.

Hệ thống dùng **AWS SAM / CloudFormation** để tạo tài nguyên từ `infra/template.yaml`. Các trang Console dùng để theo dõi và xác minh tài nguyên do stack quản lý; không tạo thủ công một bộ Lambda, bảng hoặc bucket trùng với template.

### Trình tự thực hiện

| Mục | Nội dung | Đầu ra cần kiểm tra |
| --- | --- | --- |
| 5.4.1 | [Chuẩn bị môi trường và đăng nhập]({{< relref "5-Workshop/5.4-AWS/5.4.1-preparation" >}}) | Đúng revision, danh tính, region và phạm vi lab |
| 5.4.2 | [Kiểm tra và đóng gói ứng dụng]({{< relref "5-Workshop/5.4-AWS/5.4.2-package" >}}) | Kiểm tra local đạt, gói Lambda đủ module |
| 5.4.3 | [Chuẩn bị bucket artifact]({{< relref "5-Workshop/5.4-AWS/5.4.3-artifacts" >}}) | Bucket triển khai private, mã hóa và lifecycle |
| 5.4.4 | [Tạo và thực thi change set]({{< relref "5-Workshop/5.4-AWS/5.4.4-deploy" >}}) | Change set được rà soát, stack hoàn tất, có Outputs |
| 5.4.5 | [Xác minh DynamoDB, S3 và IAM]({{< relref "5-Workshop/5.4-AWS/5.4.5-data-access" >}}) | Bảng/index/stream, CV private và quyền giới hạn |
| 5.4.6 | [Khởi tạo lab và mở website]({{< relref "5-Workshop/5.4-AWS/5.4.6-application" >}}) | Tài khoản lab, Function URL, web và API cùng origin |
| 5.4.7 | [Kiểm tra worker bất đồng bộ]({{< relref "5-Workshop/5.4-AWS/5.4.7-worker" >}}) | Mapping, retry, failure queue và trạng thái review |
| 5.4.8 | [Kiểm thử end-to-end]({{< relref "5-Workshop/5.4-AWS/5.4.8-end-to-end" >}}) | Một CV giả được đối chiếu xuyên suốt ứng dụng và AWS |
| 5.4.9 | [Giám sát và xử lý sự cố]({{< relref "5-Workshop/5.4-AWS/5.4.9-operations" >}}) | Logs, alarm, giới hạn, rollback và tham chiếu kế hoạch retirement production |

### Phạm vi và cấu hình

Region dùng trong hướng dẫn là **Asia Pacific (Singapore), `ap-southeast-1`**. Lab mới dùng tên `jd-match-cv-workshop`; hệ thống đã triển khai dùng `jd-match-cv-demo`. Chỉ thao tác trên đúng môi trường được phê duyệt. Những bước tạo/cập nhật tài nguyên, IAM, seed hoặc kiểm thử ghi dữ liệu cần được rà phạm vi và chi phí trước khi thực hiện.

| Thành phần | Cấu hình theo template |
| --- | --- |
| API Lambda và Function URL | Node.js 22, 512 MB, x86_64, timeout 30 giây; `AuthType: NONE`, ứng dụng kiểm tra phiên và quyền |
| DynamoDB | On-demand, khóa `key`, GSI `scope` và `secondary`, TTL `expires` |
| S3 CV/logo | Private, Block Public Access, SSE-S3, BucketOwnerEnforced, TLS-only |
| Review worker | Bật bằng `EnableAsyncReview=true`; 512 MB, x86_64, timeout 60 giây; IAM role riêng |
| DynamoDB Streams | `KEYS_ONLY`; mapping lọc INSERT của `application:` |
| SQS | Failure destination của mapping, giữ 14 ngày, mã hóa do SQS quản lý |
| CloudWatch | Hai log group giữ 7 ngày; ba alarm về lỗi, backlog và hàng đợi lỗi |

CloudFront, API Gateway, VPC, NAT Gateway, Cognito và NLP không thuộc phiên bản này. Frontend và API được phục vụ bởi cùng API Lambda.

### Cách đọc minh chứng

Ảnh chụp production ngày **30/11/2026** minh họa trạng thái đã quan sát; ảnh không thay cho thao tác hướng dẫn hoặc kết quả của lần chạy mới. Các ghi chú **“bổ sung sau”** ở 5.4.1–5.4.2 là ảnh terminal chưa thu, nên chưa có hình chứng minh phiên bản công cụ và kết quả đóng gói. Ảnh hẹp/dọc được giữ đúng tỷ lệ; khung turquoise chỉ có ở một số ảnh có vùng cần nhấn mạnh rõ. Chụp lần mới ở viewport desktop, giữ ngữ cảnh, che dữ liệu nhạy cảm và dùng dữ liệu giả. Không đưa mật khẩu, access key, token, cookie hoặc CV cá nhân vào báo cáo.

Bản ghi W62 ngày **30/11/2026** xác nhận stack `UPDATE_COMPLETE`, hai gói Lambda khớp hash và 16 kiểm tra công khai/quyền khách đạt. Lần thu ảnh tiếp theo đã ghi nhận PDF giả qua S3, DynamoDB, review worker và cập nhật HR; ca thứ hai xác nhận ứng viên nhìn thấy trạng thái mới cùng một thông báo trong ứng dụng. **Nghiệm thu E2E vẫn PARTIAL:** HR tải CV gốc bị lỗi yêu cầu đăng nhập. Chưa xác minh truy cập chéo công ty, email/SNS, thử tải, recovery hoặc code hash đang chạy so với gói mới.

### Tài liệu tham khảo

- [Template AWS của dự án](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/infra/template.yaml)
- [Hướng dẫn triển khai trong repository](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/DEPLOY-AWS.md)
- [Biên bản cập nhật ngày 30/11/2026](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/AWS_ROLLOUT_2026-11-30.md)
- [Deploy ứng dụng bằng AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-deploy.html)
