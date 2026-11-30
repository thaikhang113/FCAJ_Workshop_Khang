---
title: "Blog 2"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# TEAM TỰ CHỦ TRÊN AWS ĐẾN ĐÂU ĐỂ QUYỀN TRUY CẬP VẪN NẰM TRONG KIỂM SOÁT?

> **Tác giả:** Hấu Trung Thành  
> **Ngày đăng:** 29/11/2026  
> **Bài viết gốc trên AWS Study Group:** [Xem bài đăng trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2353352982096327/)

Khi tìm hiểu IAM, mình thấy việc tạo User, Role rồi gắn Policy mới giải quyết phần đầu của bài toán. Với doanh nghiệp có nhiều phòng ban và AWS Account, câu hỏi khó hơn là: làm sao để **Development** triển khai ứng dụng mà không chạm nhầm Production, **Finance** xem chi phí mà không đọc dữ liệu khách hàng, còn **Security** kiểm tra hệ thống mà không cần giữ quyền quản trị mọi thứ?

Nếu mọi yêu cầu đều chờ đội quản trị cấp quyền, công việc dễ bị chậm. Nhưng cấp `AdministratorAccess` cho tất cả lại tạo khoảng trống bảo mật. Qua việc nghiên cứu tài liệu AWS, hướng thiết kế phù hợp là **quản trị tập trung những giới hạn chung, đồng thời phân quyền thực thi cho từng team** (*Centralized Governance, Decentralized Execution*).

---

### 1. Phân quyền theo công việc, không chỉ theo tên phòng ban

Giả sử một doanh nghiệp thương mại điện tử có các bộ phận: **Development, Operations, Security, Finance, Data Engineering** và **Platform Engineering**:
* **Development** cần tạo và cập nhật ứng dụng trong môi trường Development.
* **Operations** cần đọc CloudWatch Logs và thực hiện các thao tác vận hành được phê duyệt.
* **Data Engineering** cần xử lý dữ liệu trong phạm vi pipeline được giao.
* **Finance** cần truy cập Billing và Cost Explorer.
* **Security** cần kiểm tra cấu hình, điều tra và đọc audit logs.
* **Platform** quản lý nền tảng dùng chung cùng các guardrails.

Cho tất cả quyền admin giúp giảm lỗi `AccessDenied` trước mắt, nhưng cũng mở rộng **blast radius** khi tài khoản bị chiếm quyền hoặc thao tác sai. Lộ thông tin xác thực (*credential leakage*) có thể dẫn đến truy cập trái phép và lộ dữ liệu. Nếu người dùng sửa được policy hoặc gán role mạnh hơn cho workload, còn có nguy cơ leo thang đặc quyền (*privilege escalation*). Vì vậy, tên phòng ban chỉ là điểm bắt đầu — quyền phải đi cùng nhiệm vụ, tài nguyên, môi trường và điều kiện sử dụng.

---

### 2. Tách danh tính con người khỏi danh tính ứng dụng

* **Với nhân viên:** Ưu tiên **Identity Federation** và **IAM Identity Center** thay vì tạo IAM User cùng access key dài hạn. Nhân viên đăng nhập bằng danh tính doanh nghiệp (kèm MFA), sử dụng **Permission Sets** để định nghĩa bộ quyền và nhận thông tin xác thực tạm thời (*temporary credentials*) do **AWS STS** hỗ trợ.
* **Với IAM User / Group:** IAM User chỉ nên dùng khi hệ thống không hỗ trợ cơ chế thay thế. IAM Group giúp gom quyền cho IAM User nhưng không chứa IAM Role và không thay thế mô hình nhóm của Identity Center.
* **Với Workload & CI/CD:** EC2 dùng instance role, Lambda dùng execution role, ECS dùng task role, EKS dùng Pod Identity hoặc IRSA; CI/CD bên ngoài AWS có thể liên kết qua **OIDC**.
* **Với AI Agent:** AI Agent cũng là một **workload identity**. Agent cần role riêng theo runtime, dữ liệu và công cụ được phép dùng — không mặc định thừa hưởng quyền quản trị của người triển khai.
* *Lưu ý:* Temporary credentials giảm thời gian bị lợi dụng khi lộ, nhưng **không thay thế nguyên tắc least privilege** — một phiên ngắn hạn có quyền quá rộng vẫn có thể gây thiệt hại lớn.

---

### 3. Quyền truy cập và giới hạn quyền là hai việc khác nhau

![Kiến trúc AWS Organizations Multi-Account Governance và phân quyền IAM](/images/3-BlogsPosted/blog2-iam-governance-architecture.jpg)

Trong mô hình **Multi-Account**, **AWS Organizations** quản lý các account và gom nhóm bằng **Organizational Units (OU)** (ví dụ OU cho Development, Production, cùng account Security và Log Archive riêng). Mỗi lớp policy giữ một vai trò riêng:

* **Permissions Policy** quy định role được làm gì; **Trust Policy** quy định principal nào được `AssumeRole` và với điều kiện nào.
* **Service Control Policy (SCP):** Giới hạn quyền tối đa của principal trong member accounts. SCP **không tự cấp quyền**, không áp dụng cho management account và không giới hạn service-linked roles.
* **Permissions Boundary:** Giới hạn quyền tối đa mà identity-based policies có thể cấp cho IAM User hoặc Role (và cũng không tự cấp quyền). Khi cho developer tự tạo workload role có gắn boundary, phải đồng thời khóa quyền sửa/tháo boundary để tránh bị vượt rào.
* **Resource-based Policy & ABAC:** S3 bucket policy kiểm soát truy cập ngay tại tài nguyên. ABAC cấp quyền theo thuộc tính (tag phòng ban của principal và tài nguyên), nhưng tag dùng cho phân quyền phải được bảo vệ chặt để người dùng không thể tự sửa tag nhằm nhận quyền của team khác.

---

### 4. Policy evaluation không phải lúc nào cũng là “lấy giao tất cả policy”

* Thông thường, mọi request bắt đầu ở trạng thái **implicit deny**. Một `Allow` có thể cấp quyền, nhưng **explicit deny** trong bất kỳ policy áp dụng nào luôn thắng `Allow`.
* Với quyền từ identity-based policy, **permissions boundary** và **session policy** giới hạn quyền tương ứng; **SCP** đặt giới hạn ở cấp tổ chức.
* Trong cùng một account, quyền có thể đến từ identity-based policy hoặc resource-based policy. Khi resource policy cấp quyền trực tiếp cho IAM User ARN hoặc role session ARN, một số implicit deny ở identity policy hoặc boundary sẽ không giới hạn quyền đó (nhưng explicit deny vẫn có hiệu lực).
* Truy cập **cross-account** thường cần cả quyền từ phía principal lẫn sự cho phép ở resource/trust policy; ngoài ra còn cần tính đến **Resource Control Policies (RCPs)** nếu tổ chức có áp dụng.
* Vì vậy, khi gặp `AccessDenied`, cần kiểm tra đúng principal thực sự, action, resource, request context và các lớp policy liên quan thay vì gắn thêm quyền rộng để thử.

---

### 5. Đặt các phòng ban vào luồng truy cập cụ thể

Trong ví dụ thương mại điện tử: Development chỉ triển khai ở Development Account (Production dùng pipeline riêng có phê duyệt); Operations đọc CloudWatch Logs trong phạm vi ứng dụng được phép; Finance xem Billing/Cost Explorer theo phạm vi account cấu hình; Security đọc cấu hình/audit logs; Data Engineering chỉ truy cập dataset và pipeline được giao.

Ví dụ một statement cho phép role triển khai chỉ được truyền (`iam:PassRole`) đúng một execution role cho AWS Lambda:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PassApprovedRoleToLambda",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::111122223333:role/app-dev/OrderProcessor",
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "lambda.amazonaws.com"
        }
      }
    }
  ]
}
```

* Policy này chỉ cho phép `iam:PassRole` với đúng role đích và đúng dịch vụ `lambda.amazonaws.com` (role được pass phải cùng account với dịch vụ nhận role).
* *Lưu ý quan trọng:* Nếu developer có quyền sửa code của một hàm Lambda đang chạy bằng role mạnh, họ có thể gián tiếp tận dụng quyền của role đó — do đó giới hạn `PassRole` phải đi kèm kiểm soát quyền workload.

---

### 6. Những lỗi nên kiểm tra trước khi mở rộng hệ thống

* Thay thế `AdministratorAccess` tràn lan bằng role theo nhiệm vụ; thay thế IAM User dùng chung bằng danh tính cá nhân để đảm bảo truy vết.
* Thu hồi ngay các access key bị hardcode/rò rỉ và chuyển sang federation hoặc workload role.
* Rà soát định kỳ quyền không còn sử dụng bằng **IAM Access Analyzer** (phát hiện truy cập public/cross-account, kiểm tra policy và sinh policy theo hoạt động thực tế — luôn cần review & kiểm thử trước khi áp dụng).
* Cấu hình đúng **AWS CloudTrail** để audit (lưu ý: không có API event riêng tên `PassRole`, mà cần theo dõi các sự kiện tạo/cập nhật tài nguyên nhận role).
* **Với AI Agent:** System Prompt chỉ hướng dẫn hành vi — quyền truy cập thực tế bắt buộc phải được giới hạn ở lớp **IAM** và lớp công cụ, kèm bước phê duyệt riêng cho thao tác nhạy cảm.

---

### Kết luận

Giá trị cốt lõi của IAM trong doanh nghiệp nằm ở khả năng **giao quyền mà vẫn giữ được ranh giới trách nhiệm**: các team tự chủ cần quyền đủ dùng, các guardrails khó bị vô hiệu hóa và hệ thống audit logs đủ chi tiết để kiểm tra bất cứ lúc nào.

---

### Tài liệu tham khảo

* [IAM Security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
* [IAM Identity Center Permission Sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html)
* [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
* [Permissions boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)
* [Service Control Policies (SCPs)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
* [Granting a user permissions to pass a role to an AWS service (`iam:PassRole`)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)
