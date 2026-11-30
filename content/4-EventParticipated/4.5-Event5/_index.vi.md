---
title: "Event 5"
date: 2026-11-21
weight: 1
chapter: false
pre: " <b> 4.5. </b> "
---

# Bài thu hoạch “AWS Student Community Day Vietnam 2026”

### Mục Đích Của Sự Kiện

- Ngày hội giao lưu, kết nối cộng đồng sinh viên yêu thích Cloud & AI từ nhiều trường đại học tại TP.HCM
- Gặp gỡ và trao đổi kinh nghiệm học tập với các Lead của các câu lạc bộ AWS Student Builder Groups tại các trường đại học
- Chia sẻ kiến thức thực tế về các phương pháp bảo mật máy chủ ảo Amazon EC2 trên AWS

### Đơn Vị Tổ Chức & Diễn Giả

- **Các Lead của AWS Student Builder Groups (SBG)** đến từ các trường đại học (HUFLIT, HCMUTE, PTIT, SGU...)
- **Cộng đồng AWS Study Group & First Cloud AI Journey (FCAJ)**

### Nội Dung Nổi Bật

#### Các phương pháp bảo mật cho Amazon EC2

- **Nguyên tắc cấu hình Security Group**: Tuyệt đối không mở `0.0.0.0/0` (cho phép mọi IP truy cập) đối với các cổng quản trị như SSH (port 22) hoặc RDP (port 3389)
- **Giới hạn phạm vi truy cập**: Chỉ mở đúng port dịch vụ cần thiết và giới hạn theo địa chỉ IP cụ thể hoặc Security Group nội bộ
- **Quản lý truy cập an toàn**: Kết hợp dùng Private Subnet, IAM Role cho EC2 và kết nối qua SSM Session Manager thay vì mở port công khai ra Internet

#### Giao lưu cộng đồng sinh viên & các Lead trường đại học

- **Kết nối liên trường**: Giao lưu trực tiếp với sinh viên và các Lead câu lạc bộ AWS từ nhiều trường đại học khác nhau
- **Chia sẻ kinh nghiệm học tập**: Trao đổi cách tự học lab AWS, kinh nghiệm làm đồ án/workshop và hoạt động cộng đồng

### Những Gì Học Được

#### Bảo Mật Hạ Tầng EC2

- **Không để `0.0.0.0/0` bừa bãi**: Luôn kiểm tra kỹ Inbound Rules của Security Group để tránh lộ máy chủ ra Internet
- **Least Privilege cho mạng và quyền hạn**: Chỉ cấp quyền và mở kết nối tối thiểu vừa đủ cho ứng dụng hoạt động

#### Mở Rộng Mối Quan Hệ (Networking)

- **Quen biết thêm nhiều bạn và các Lead đại học**: Học hỏi được cách các bạn Lead ở các trường khác tổ chức nhóm học và làm dự án Cloud

### Ứng Dụng Vào Công Việc

- **Rà soát Security Group khi làm lab & Workshop**: Luôn kiểm tra không để rule `0.0.0.0/0` ở các cổng nhạy cảm của EC2 và RDS
- **Học hỏi từ cộng đồng**: Giữ kết nối với các bạn và các anh chị quen được tại sự kiện để trao đổi khi làm bài Workshop

### Trải nghiệm trong event

Tham gia **“AWS Student Community Day Vietnam 2026”** ngày 21/11/2026 tại tầng 26 Bitexco là buổi giao lưu cuối tuần rất vui và gần gũi:

#### Học về bảo mật EC2 dễ nhớ, thực tế
- Nắm được các cách bảo mật cho máy chủ EC2, nhớ kỹ nguyên tắc không cấu hình `0.0.0.0/0` tùy tiện trong Security Group.

#### Giao lưu với mọi người và các Lead đại học
- Phần chính của sự kiện có không khí giao lưu rất cởi mở, giúp em làm quen được thêm nhiều bạn mới và nhiều anh chị/bạn Lead đến từ các trường đại học khác nhau.

#### Bài học rút ra
- Bảo mật EC2 bắt đầu từ những thói quen cơ bản nhất như kiểm soát chặt địa chỉ IP (`không để 0.0.0.0/0`) trên Security Group.
- Tham gia cộng đồng giúp mở rộng mối quan hệ và có thêm nhiều người bạn cùng đam mê Cloud.

#### Một số hình ảnh khi tham gia sự kiện
![Ảnh check-in tham gia sự kiện AWS Student Community Day Vietnam 2026](/images/event5-checkin.jpg)

> Tổng thể, sự kiện không chỉ giúp em nhớ kỹ nguyên tắc bảo mật máy chủ EC2 mà còn là ngày giao lưu rất ý nghĩa, giúp em quen biết thêm nhiều bạn bè và các Lead đến từ nhiều trường đại học.
