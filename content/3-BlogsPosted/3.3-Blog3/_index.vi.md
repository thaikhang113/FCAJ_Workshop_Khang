---
title: "Blog 3"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# HARNESS TRÊN BEDROCK CHO DOANH NGHIỆP: MỖI PHÒNG BAN TỰ “ĐÓNG KHUNG” AI AGENT CỦA RIÊNG MÌNH

> **Tác giả:** Cao Thái Khang  
> **Ngày đăng:** 29/11/2026  
> **Bài viết gốc trên AWS Study Group:** [Xem bài đăng trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2353321138766178/)

Hôm trước mình có chia sẻ về việc trải nghiệm **AgentCore Harness** trên **Amazon Bedrock** ở góc độ cá nhân: một người, một agent, một bài lab nhỏ. Hôm nay, mình muốn nâng góc nhìn lên tầm doanh nghiệp: nếu cả một công ty muốn đưa AI agent vào từng phòng ban thì sao? Liệu Harness có đủ “chín” để mỗi team tự xây agent của mình mà không phá vỡ governance chung? Câu trả lời là **có** — và đó chính là lý do Harness được thiết kế.

---

### 1. Vấn đề của doanh nghiệp: Agent nào cũng cần, nhưng không thể “mạnh ai nấy làm”

Hãy tưởng tượng một công ty có 5 phòng ban: **Nhân sự (HR), Tài chính (Finance), CSKH, Vận hành (Ops)** và **Kỹ thuật (Engineering)**:
* **HR** cần agent đọc CV, tóm tắt ứng viên, tra cứu chính sách nội bộ.
* **Finance** cần agent đối soát hóa đơn, tra cứu công nợ, tổng hợp báo cáo.
* **CSKH** cần agent tra cứu đơn hàng, xử lý khiếu nại, soạn phản hồi.
* **Vận hành** cần agent giám sát log, phát hiện bất thường, đề xuất xử lý.
* **Kỹ thuật** cần agent đọc tài liệu API, viết script, kiểm tra cấu hình.

Nếu để mỗi team tự dựng agent bằng framework riêng, tự quản lý memory, tự nối tool và viết vòng lặp orchestration, doanh nghiệp sẽ rơi vào cảnh 5 “hệ sinh thái agent” rời rạc: không kiểm soát được agent nào gọi API gì, ai được invoke agent nào, và dữ liệu có bị rò rỉ giữa các phòng ban hay không. Đây không phải bài toán *“model thông minh hay không”*, mà là bài toán **vận hành và kiểm soát**.

**AgentCore Harness** biến việc tạo agent từ “viết code orchestration” thành **khai báo có kiểm soát**: mỗi phòng ban có harness riêng, nhưng tất cả cùng chạy trên một nền tảng runtime, identity và observability thống nhất của AgentCore.

---

### 2. Mỗi phòng ban một harness: “Cá nhân hóa” trong “khuôn khổ chung”

Điểm mạnh nhất của mô hình Harness cho doanh nghiệp là tách biệt phần **tri thức nghiệp vụ (domain knowledge)** của từng phòng ban khỏi phần hạ tầng chung. Một harness được khai báo gồm: `model`, `system prompt`, `tools`, `skills` và `memory`:

* **Model & Tools:** Có thể được giới hạn bởi quản trị trung tâm (chỉ dùng model đã phê duyệt và chỉ gọi các tool nằm trong allowlist).
* **Skills:** Nơi mỗi phòng ban tự do thể hiện nghiệp vụ (markdown + script chứa từ điển thuật ngữ nội bộ, quy trình, cách dùng API đặc thù). Skills hỗ trợ 4 nguồn: **AWS Skills dựng sẵn, Git (HTTPS), Amazon S3**, hoặc **filesystem path**.
* **System Prompt:** Định hình vai trò và ngữ cảnh hoạt động của agent trong phòng ban.

Nhờ vậy, HR quản lý skill chính sách nghỉ phép, Finance quản lý skill đối soát, CSKH quản lý skill đổi trả trên các thư mục S3 riêng của mình; còn tầng runtime, memory, identity và gateway do đội Platform / CCoE vận hành tập trung — đúng tinh thần **“self-service có kiểm soát”**.

---

### 3. Năm lớp “rào chắn” giữ cho mỗi harness không vượt quyền

1. **Cách ly phiên (Session Isolation):** Mỗi phiên chạy harness được cô lập trong một **Firecracker microVM** riêng biệt (CPU, memory, filesystem tách biệt hoàn toàn), ngăn dữ liệu phòng Tài chính và phòng HR nhìn thấy nhau khi chạy đồng thời.
2. **Identity & Execution Role (Outbound Auth):** Mỗi harness có một IAM execution role riêng quyết định agent được chạm tới tài nguyên nào (S3 bucket, Lambda, database).
3. **Inbound Auth (Xác thực người gọi agent):** Mỗi harness hỗ trợ **SigV4 (IAM)** hoặc **OAuth JWT** (qua Amazon Cognito, Auth0, Okta hoặc OIDC). Nhờ gán đúng IAM policy hoặc JWT scope, nhân viên phòng Kinh doanh không thể invoke agent của phòng Tài chính/HR.
4. **AgentCore Gateway & Tool Access:** Đặt các tool sau **AgentCore Gateway** như một “cửa khẩu” để áp chính sách, xác thực và ghi log tập trung, đảm bảo agent phòng nào chỉ gọi được tool của phòng đó.
5. **Observability:** Mọi bước chạy của harness được trace về **Amazon CloudWatch**, giúp đội platform nắm rõ tần suất sử dụng, lịch sử gọi tool và phát hiện bất thường.

---

### 4. Ví dụ cụ thể: Cùng một nền tảng, ba harness khác nhau

![Kiến trúc Amazon Bedrock AgentCore Harness cho doanh nghiệp nhiều phòng ban](/images/3-BlogsPosted/blog3-bedrock-harness-architecture.jpg)

Trong cùng một công ty thương mại điện tử:

* **Harness của CSKH:**
  * **Model:** Claude Haiku (chi phí thấp, phản hồi nhanh cho hội thoại).
  * **Skill:** `cs-refund-policy` (markdown quy tắc đổi trả, thời hạn, ngoại lệ).
  * **Tools:** `lookup_order`, `check_refund_status` (qua Gateway).
  * **Execution Role:** Chỉ đọc bảng `orders` và gọi Lambda `refund-check`.
  * **Inbound Auth:** OAuth JWT qua Cognito, chỉ cho nhóm `cs-team` invoke.
* **Harness của Vận hành (Ops):**
  * **Model:** Claude Sonnet (khả năng suy luận tốt hơn để phân tích log).
  * **Skill:** `ops-runbook` (các bước xử lý sự cố thường gặp, ngưỡng cảnh báo).
  * **Tools:** `read_cloudwatch_logs`, `describe_ecs_service` (qua Gateway).
  * **Execution Role:** Chỉ có quyền đọc log và mô tả tài nguyên (Read-Only, không có quyền sửa).
  * **Inbound Auth:** SigV4 (IAM), chỉ role `ops-oncall` được invoke.
* **Harness của HR:**
  * **Model:** Claude Haiku.
  * **Skill:** `hr-policy-dictionary` (từ điển chính sách nội bộ, mã phòng ban, quy trình).
  * **Tools:** `search_hr_docs` (RAG qua Knowledge Base).
  * **Execution Role:** Chỉ đọc bucket `hr-docs`, không gọi ra ngoài.
  * **Inbound Auth:** OAuth JWT qua Cognito, chỉ nhóm `hr-team` invoke.

Cả ba harness đều được khởi tạo qua cùng một cơ chế `CreateHarness` / `InvokeHarness`: đội Platform quản lý rào chắn chung, còn từng phòng ban tự cập nhật skill và prompt trên S3.

---

### 5. Lưu ý thực tế khi triển khai

* **Đừng để “self-service” biến thành “self-governance”:** Phòng ban tự viết skill/prompt, nhưng model, tool và execution role phải do đội platform phê duyệt.
* **Version hóa và review Skill:** Tri thức nghiệp vụ dễ phát sinh sai sót, nên lưu skill trong Git hoặc S3 bật Versioning kèm quy trình review trước khi trỏ harness sang bản mới.
* **Bật logging và gắn Cost Allocation Tags ngay từ đầu:** Bật trace về CloudWatch và gắn tag theo phòng ban (`team:cs`, `team:hr`, `team:ops`) để quy chi phí về đúng bộ phận khi mở rộng quy mô.

---

### 6. Kết luận

**AgentCore Harness trên Amazon Bedrock** là một mô hình vận hành AI agent chuẩn doanh nghiệp: mỗi phòng ban tự định nghĩa “khung xương” agent cho nghiệp vụ của mình, đồng thời vẫn giữ vững cách ly phiên, kiểm soát quyền hai chiều (inbound & outbound), gateway và khả năng quan sát tập trung ở tầng nền tảng.

---

### Tài liệu tham khảo

* [Amazon Bedrock AgentCore Developer Guide – AgentCore harness](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness.html)
* [Amazon Bedrock AgentCore Developer Guide – Harness tools](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-tools.html)
* [Config, Not Code: Build and Deploy an AI Agent on AWS with the AgentCore Harness – AWS Builder Center](https://builder.aws.com/content/3KPizpxtEYd5pqtt8dOpZKkdpz7/config-not-code-build-and-deploy-an-ai-agent-on-aws-with-the-agentcore-harness)
* [AWS::BedrockAgentCore::Harness – CloudFormation Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-bedrockagentcore-harness.html)
