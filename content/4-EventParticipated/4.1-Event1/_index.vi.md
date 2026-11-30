---
title: "Event 1"
date: 2026-09-26
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch “Kickoff FCAJ Buildrathon 2026 (Season 01) – Code the Future with CMC Global”

### Mục Đích Của Sự Kiện

- Khởi động hành trình FCAJ Buildrathon 2026 (Season 01) kéo dài 6 tháng cho cộng đồng Cloud & AI
- Chia sẻ tư duy thiết kế và xây dựng AI Agent thực chiến trong doanh nghiệp qua Talkshow *"The Thinking Behind Building The Bot"*
- Phân tích, giải mã các bài test kỹ thuật thực tế cùng chuyên gia
- Kết nối cộng đồng sinh viên thực tập FCAJ với các chuyên gia từ CMC Global

### Danh Sách Diễn Giả

- **Huỳnh Hoàng Long** - Host / Đại diện cộng đồng AWS Study Group (First Cloud AI Journey)
- **Các chuyên gia kỹ thuật từ CMC Global** - Diễn giả Talkshow *"The Thinking Behind Building The Bot"*

### Nội Dung Nổi Bật

#### Tư duy xây dựng AI Agent thực chiến (“The Thinking Behind Building The Bot”)

- **Từ Chatbot sang AI Agent**: Chuyển từ hỏi – đáp đơn lẻ (stateless) sang Agent có khả năng giữ ngữ cảnh (Memory) và gọi API thực thi tác vụ
- **Prompt Engineering**: Cấu trúc câu lệnh rõ ràng để định hướng hành vi và đầu ra của Bot
- **RAG & Knowledge Base**: Kết nối Bot với kho tài liệu nội bộ để trả lời chính xác, tránh lỗi AI tự suy diễn (Hallucination)

#### Kiến trúc triển khai Bot trên AWS

- **Serverless Backend**: Kết hợp Amazon API Gateway, AWS Lambda và cơ sở dữ liệu để tự động co giãn theo lượng người dùng
- **Amazon Bedrock**: Tích hợp các mô hình ngôn ngữ lớn (LLM) trên AWS an toàn, không cần tự quản lý hạ tầng GPU
- **Security & Guardrails**: Phân quyền IAM chặt chẽ và kiểm soát nội dung đầu ra để bảo vệ dữ liệu doanh nghiệp

#### Giải mã thử thách kỹ thuật (AI Agent Mini-Challenge)

- **Phân tích đề bài**: Làm rõ yêu cầu đầu vào, đầu ra và các trường hợp lỗi (edge cases) trước khi viết code
- **Tối ưu hiệu năng & chi phí**: Lựa chọn dịch vụ và mô hình phù hợp với bài toán thực tế
- *(Lưu ý: Trong sự kiện có phần kết nối 1-1 với HR CMC Global nhưng em không tham gia phần HR mà chỉ tập trung theo dõi nội dung chuyên môn tại hội trường)*

### Những Gì Học Được

#### Tư Duy Thiết Kế

- **Problem-first approach**: Hiểu rõ bài toán nghiệp vụ và luồng dữ liệu trước khi bắt tay vào code
- **Kiểm soát dữ liệu**: Luôn dùng dữ liệu xác thực (Knowledge Base) làm căn cứ cho hệ thống trả lời

#### Kiến Trúc Kỹ Thuật

- **Kết hợp Serverless cho AI/Web App**: Tận dụng S3, API Gateway, Lambda và DynamoDB để tối ưu chi phí
- **Bảo mật từ đầu**: Áp dụng IAM Least Privilege cho từng thành phần trong hệ thống

### Ứng Dụng Vào Công Việc

- **Lộ trình học 12 tuần**: Học chắc các dịch vụ nền tảng (IAM, VPC, EC2, S3, Lambda, DynamoDB) trên First Cloud Journey
- **Chuẩn bị Proposal & Workshop**: Vẽ sơ đồ kiến trúc và xác định luồng dữ liệu rõ ràng trước khi triển khai
- **Kiểm soát chi phí**: Ước tính chi phí vận hành bằng AWS Pricing Calculator

### Trải nghiệm trong event

Tham gia buổi **“Kickoff FCAJ Buildrathon 2026 (Season 01)”** cùng hơn 300 builders tại văn phòng AWS tầng 26 Bitexco là trải nghiệm mở đầu kỳ thực tập rất bổ ích:

#### Học hỏi từ các diễn giả doanh nghiệp
- Các anh chị diễn giả từ AWS Study Group và CMC Global chia sẻ góc nhìn rất thực tế về cách thiết kế một con Bot hoàn chỉnh.
- Qua phần phân tích bài test kỹ thuật trên sân khấu, em hiểu thêm cách tiếp cận và gỡ lỗi hệ thống bài bản.

#### Không khí học tập sôi nổi của cộng đồng
- Được giao lưu, làm quen với các bạn thực tập sinh cùng kỳ theo tinh thần *"Pay It Forward"*.
- Có thêm định hướng rõ ràng cho việc học các dịch vụ AWS và làm đề tài cuối khóa.

#### Bài học rút ra
- Thiết kế một ứng dụng hay AI Agent thực tế cần chú trọng vào kiến trúc nền tảng, dữ liệu, bảo mật và chi phí chứ không chỉ gọi API đơn thuần.
- Luôn phân tích kỹ yêu cầu bài toán trước khi triển khai kỹ thuật.

#### Một số hình ảnh khi tham gia sự kiện
* Do ảnh chụp tập thể hơn 300 người tại hội trường nên ảnh cắt cận mặt em hơi mờ, em xin đính kèm thêm link ảnh gốc trên Facebook của sự kiện: [Link ảnh gốc sự kiện trên Facebook](https://www.facebook.com/photo?fbid=3259874814401506&set=pcb.2291343874963905)

![Ảnh tham gia sự kiện Kickoff FCAJ Buildrathon 2026](/images/event1-checkin.png)

> Tổng thể, sự kiện Kickoff đã giúp em hiểu rõ định hướng thực hành thực tế của chương trình FCAJ và tiếp thêm nhiều động lực cho 12 tuần thực tập.
