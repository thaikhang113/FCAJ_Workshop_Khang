---
title: "Kiểm thử end-to-end"
date: 2026-11-30T00:00:00+07:00
weight: 8
chapter: false
pre: " <b> 5.4.8. </b> "
---

Mục 1–6 giữ minh chứng **ca đầu**. **Mục 7** bổ sung ca thứ hai đã xác minh phía ứng viên và thông báo. Lỗi tải CV gốc vẫn chưa giải quyết.

### 1. Chuẩn bị một tình huống có thể đối chiếu

Lần thu minh chứng ngày **30/11/2026** sử dụng production hiện có, một ứng viên giả và một PDF có văn bản, sau khi được duyệt. Bắt đầu gửi thành công lúc **11:32:20 giờ Việt Nam / 04:32:20 UTC**; ảnh đơn đã nộp thu lúc **11:33:36 / 04:33:36 UTC**. Timestamp DynamoDB đã đối chiếu ở bước 3. Storage, kết quả review và chuyển trạng thái HR đã có minh chứng; tải CV qua HR gặp lỗi xác thực và ứng viên ca đầu chưa đăng nhập lại để xác minh mốc mới (ca thứ hai đã xác minh ở mục 7). Toàn ca E2E chưa đạt.

| Thành phần | Giá trị dùng trong lần thử |
| --- | --- |
| Website | [JD Match CV production](https://rzknkxhn4fzh7jyinbmeckhtba0mwxmp.lambda-url.ap-southeast-1.on.aws/) |
| Ứng viên | Workshop Candidate E2E, dữ liệu giả |
| Tin | Frontend Developer Intern / Mạch số Studio |
| Job ID | `demo-machso-frontend-intern` |
| Hạn nộp công khai | 28/01/2027 |
| File | [workshop-candidate-e2e.pdf](../../../../images/jd-match-cv/e2e-2026-11-30/workshop-candidate-e2e.pdf), 2.925 bytes, một trang |
| Phạm vi | Một tài khoản giả, một đơn được xác nhận trên UI; không thử tải |

Nếu tái lập, dùng tài khoản giả riêng của bạn và giữ lại thông tin truy cập ở nơi riêng tư. Không dùng mật khẩu AWS cho ứng dụng. Mỗi lượt chỉ dùng một vai trò; các tab chung trình duyệt chia sẻ phiên đăng nhập.

HR tạo hoặc chọn một tin đang Published, còn hạn nộp và có tiêu chí hợp lệ. Dùng vị trí “Frontend Developer — Workshop” nếu cần tin riêng. CV giả có tên “Ứng viên Workshop”, thông tin liên hệ thuộc `.example`, không có dữ liệu cá nhân. Ví dụ nội dung để xuất PDF:

```text
Workshop Candidate — synthetic CV for testing only.
Built a React and TypeScript application for managing sample job listings.
Implemented form validation and worked with a Node.js API.
Designed sample data and deployed a learning application using AWS Lambda.
This document contains fictional experience and must not be used for recruitment.
```

Chọn từ khóa theo JD do HR quản lý để biết phần nào cần xuất hiện trong kết quả. Không đặt trước điểm số kỳ vọng nếu chưa đối chiếu rubric. Kiểm tra định dạng và kích thước theo giới hạn upload thực tế của form.

**Ảnh 5.4.8-A — JD và tiêu chí trước nộp, chụp thật 30/11/2026.**

1. Mở website, chọn **Việc làm** rồi chọn **Frontend Developer Intern**.
2. Đối chiếu công ty **Mạch số Studio**, hạn nộp **28/01/2027** và yêu cầu công khai. Khi chưa đăng nhập, cuối trang có nút **Đăng nhập để ứng tuyển**.

![JD công khai và yêu cầu đăng nhập trước ứng tuyển](../../../../images/jd-match-cv/e2e-2026-11-30/03-job-detail-guest.jpg)

3. HR có quyền mở **Quản lý tuyển dụng**, chọn đúng **Frontend Developer Intern** ở cột vị trí rồi bấm **Tiêu chí JD**. Lần thử ghi nhận phiên bản 1: JavaScript 30, CSS 25, React 20, Git 15, Dự án cá nhân 10. Đây là màn hình HR, không phải dữ liệu trả cho ứng viên.

![HR kiểm tra rubric của đúng tin trước lần nộp](../../../../images/jd-match-cv/e2e-2026-11-30/10-hr-job-rubric.jpg)

4. Bấm **Đóng tiêu chí**. Trước lần nộp thành công, HR thấy **0 hồ sơ** của đúng tin. Không thay rubric chỉ để ép kết quả của CV mẫu.

![Tin được chọn có 0 hồ sơ trước khi nộp](../../../../images/jd-match-cv/e2e-2026-11-30/09-hr-job-empty.jpg)

### 2. Kiểm tra ứng viên nộp hồ sơ

1. Ở cuối JD, bấm **Đăng nhập để ứng tuyển**. Trang đăng nhập giữ Job ID để quay lại đúng vị trí.

![Màn hình đăng nhập giữ vị trí đang ứng tuyển](../../../../images/jd-match-cv/e2e-2026-11-30/04-login-required.jpg)

2. Nếu chưa có tài khoản, bấm **Đăng ký**. Điền tên giả, email thuộc `.example` và mật khẩu riêng ít nhất 8 ký tự, rồi bấm **Tạo tài khoản**. Không công khai mật khẩu trong ảnh.

![Form tạo tài khoản ứng viên trước khi nhập thông tin](../../../../images/jd-match-cv/e2e-2026-11-30/05-register-empty.jpg)

3. Sau đăng nhập, kiểm tra góc phải ghi **Workshop Candidate E2E / Ứng viên**. Mở lại đúng JD, xuống **Ứng tuyển vị trí này**, bấm **Chọn CV PDF hoặc DOCX**.
4. Chọn PDF mẫu, kiểm tra tên `workshop-candidate-e2e.pdf`. Giới hạn form là PDF/DOCX tối đa 3 MB; lần thử dùng PDF để kiểm tra review worker.

**Ảnh 5.4.8-B — chọn file và đơn đã nộp, chụp thật 30/11/2026.**

![Ứng viên giả chọn đúng CV PDF trước khi gửi](../../../../images/jd-match-cv/e2e-2026-11-30/11-candidate-cv-ready.jpg)

5. Bấm **Nộp CV** một lần; chờ kết quả. Không gửi lại khi chưa biết request trước đã lưu hay chưa. Nếu tự dùng DevTools Network, chỉ ghi status/thời gian; không công khai cookie, token hoặc request body. Lần thu này ghi kết quả UI, chưa thu HTTP status của request nộp.
6. Trang **Đơn đã nộp** hiển thị đúng JD, công ty, file và trạng thái **Đã nộp**. Ảnh dưới xác nhận bước ứng viên chạy trên production.

![Ứng viên thấy đúng một đơn của PDF mẫu với trạng thái Đã nộp](../../../../images/jd-match-cv/e2e-2026-11-30/12-candidate-application-submitted.jpg)

### 3. Đối chiếu S3, DynamoDB và worker

**Ảnh 5.4.8-C — cùng một đơn trên DynamoDB, S3 và worker, chụp 30/11/2026.**

1. Mở **DynamoDB → PartiQL editor**. Chỉ truy vấn khóa của đơn giả, không scan toàn bảng:

```sql
SELECT "key", "value" FROM "jd-match-cv-demo"
WHERE "key" = 'application:7b1e26306ffeac86417dc03f24bbbb02b0e1467faf2d5068762318490cec0fb0'
```

2. Bấm **Run → JSON view**. Trường `value` là chuỗi JSON; đối chiếu các giá trị dưới, không chụp user/session hoặc đơn khác:

| Trường | Giá trị thực tế |
| --- | --- |
| Application ID | `7b1e26306ffeac86417dc03f24bbbb02b0e1467faf2d5068762318490cec0fb0` |
| Job ID | `demo-machso-frontend-intern` |
| Candidate ID giả | `3cff3a77-7f2d-4dd9-85f2-ba4a4125938f` |
| File key | `a8bd87d0-acf5-49a7-beb7-5fc42353248d.pdf` |
| submittedAt | `2026-11-30T04:32:19.595Z` |
| reviewedAt / reviewState | `2026-11-30T04:32:21.891Z` / `completed` |
| criteriaVersion | `1`, snapshot 5 tiêu chí |

![JSON của đúng application giả](../../../../images/jd-match-cv/e2e-2026-11-30/43-synthetic-application-json.jpg)

3. Mở **S3 → bucket CV → Objects**. Lọc đúng key `cv/a8bd87d0-acf5-49a7-beb7-5fc42353248d.pdf`, rồi bấm object.

![S3 lọc đúng object của CV giả](../../../../images/jd-match-cv/e2e-2026-11-30/22-s3-filtered-object.jpg)

4. Trong **Properties**, đối chiếu Last modified **11:32:20 UTC+07**, size **2.9 KB** trên Console / **2.925 bytes** file mẫu. Object ở Singapore, mã hóa **SSE-S3**. ETag `30f3fd7a63279d33cf9ceffaca83daa7` khớp MD5 file mẫu; CRC32 `zzO+/w==` cũng khớp. Chưa tải về để so từng byte, nên chỉ kết luận khớp metadata/checksum.

![Object CV giả: key, thời gian và kích thước; owner đã che](../../../../images/jd-match-cv/e2e-2026-11-30/23-s3-object-overview.jpg)

![SSE-S3 và CRC32 của object thật](../../../../images/jd-match-cv/e2e-2026-11-30/24-s3-object-encryption.jpg)

5. Mở **CloudWatch → Logs → /aws/lambda/jd-match-cv-demo-review**, chọn stream có sự kiện **04:32:20–04:32:21 UTC**. START `04:32:20.856Z`, END/REPORT `04:32:21.951Z`; `reviewedAt` của đơn nằm trong khoảng này. Duration **1094.68 ms**, Billed **1583 ms**, Max Memory **122 MB**, Init **487.85 ms**. Log không chứa application ID khi thành công; không gọi đây là trace xuyên dịch vụ. Hai timestamp item chênh **2,296 giây (2296 ms)** trong mẫu này, không phải benchmark tải.

![Invocation worker trong cửa sổ xử lý đơn giả](../../../../images/jd-match-cv/e2e-2026-11-30/31-worker-invocation-log.jpg)

Worker `completed` chỉ nghĩa là đã kết thúc xử lý. HR thấy **0/100**, JavaScript/CSS/React/Git có đoạn trích nhưng ở **Cần HR xác nhận**; Dự án cá nhân **Chưa tìm thấy bằng chứng**. Không coi completed là đạt tiêu chí tuyển dụng hoặc tự đổi điểm để ảnh đẹp.

### 4. Kiểm tra HR và ranh giới quyền

**Ảnh 5.4.8-D — HR đọc kết quả và chuyển trạng thái; tải CV còn lỗi.**

1. Đăng nhập HR có quyền; mở **Quản lý tuyển dụng → Frontend Developer Intern** của **Mạch số Studio**. Chọn **Workshop Candidate E2E**. Kiểm tra có đúng một hồ sơ và tên file `workshop-candidate-e2e.pdf`.
2. Mở tiêu chí **JavaScript** để đọc đoạn trích **Trang 1**. Điểm quan sát là **0/100**, trạng thái review cần HR xác nhận.

![HR thấy đúng ứng viên giả và kết quả đối chiếu](../../../../images/jd-match-cv/e2e-2026-11-30/44-hr-synthetic-review.jpg)

3. Tại **Trạng thái tuyển dụng**, chọn **Đang xem xét**. Tải lại danh sách, chọn lại đúng JD. Trạng thái vẫn giữ; **Đã nộp** và **Đang xem xét** bị khóa chuyển lùi.
4. Lịch sử ghi HR cập nhật lúc **13:31 ngày 30/11/2026**. Truy vấn lại đúng khóa DynamoDB: `status="Đang xem xét"`, sự kiện `previousStatus="Đã nộp"`, `newStatus="Đang xem xét"`, `changedAt="2026-11-30T06:31:08.464Z"`. Không thay đổi hồ sơ thật.

![HR chuyển trạng thái và lịch sử lưu sau tải lại](../../../../images/jd-match-cv/e2e-2026-11-30/45-hr-under-review.jpg)

5. Bấm **Tải CV gốc**. Lần thu chuyển tới `/api/admin/applications/<applicationId>/cv` và trả `{"error":"Vui lòng đăng nhập để tiếp tục."}`. Chưa thu status HTTP của lần này. Download không hoàn tất; không đánh dấu PASS. Sau quay lại, giao diện yêu cầu đăng nhập. Chưa xác định nguyên nhân; cần đối chiếu cơ chế phiên của luồng tải trước sửa.

![Lỗi xác thực khi HR mở link tải CV giả](../../../../images/jd-match-cv/e2e-2026-11-30/46-hr-download-auth-error.jpg)

6. Đăng nhập lại **đúng Workshop Candidate E2E**, mở **Đơn đã nộp** và kiểm tra **Đang xem xét**. Bước này chưa hoàn tất với ca đầu; ca thứ hai đã xác minh độc lập ở mục 7; nhãn “Ứng viên thấy trạng thái” trên màn HR không thay minh chứng ở tài khoản ứng viên.
7. Kiểm tra HR khác công ty/ứng viên thứ hai chỉ trên account và đơn giả được duyệt. Lần này chưa chạy ca truy cập chéo quyền; không suy ra từ S3 private hoặc khách bị chặn.

### 5. Ghi kết quả thật

| Ca kiểm tra | Kết quả / thời điểm | Minh chứng |
| --- | --- | --- |
| Khách xem JD, bị yêu cầu đăng nhập khi nộp | PASS trên UI, 30/11/2026 | 5.4.8-A/B |
| Ứng viên nộp PDF và thấy đơn | PASS trên UI; gửi 11:32:20, thu ảnh 11:33:36 giờ Việt Nam | 5.4.8-B |
| Item đơn khớp object S3 | PASS metadata/checksum; chưa so byte tải về | 5.4.8-C |
| Worker cập nhật review cho đúng đơn | PASS trạng thái completed; tương quan item/log theo thời gian, không có trace ID xuyên dịch vụ | 5.4.8-C |
| HR đọc kết quả và cập nhật mốc | PASS; Đang xem xét lưu ở UI/DynamoDB lúc 13:31:08 | 5.4.8-D |
| HR tải CV gốc | FAIL: yêu cầu đăng nhập; chưa hoàn tất download | 5.4.8-D |
| Ứng viên thấy trạng thái mới; truy cập ngoài quyền bị chặn | Chưa nghiệm thu toàn ca | 5.4.8-D |

Các bước đã chạy dùng production hiện có; ca đầu chưa PASS vì lỗi tải CV và thiếu quan sát ứng viên; ca thứ hai đã bổ sung quan sát ứng viên ở mục 7, lỗi tải CV vẫn còn. W62 `5f3bf15` là bằng chứng cũ. Console hiện có change set `main-2390f68-20261130` sửa hai Lambda; chưa dùng tên change set để xác nhận code hash của toàn bộ gói đang chạy. Nếu lỗi HTTP 5xx, AccessDenied, file không khớp hoặc trạng thái không cập nhật, dừng gửi mới và kiểm tra log.

### 6. Xử lý tình huống đổi phiên giữa các tab

Lần bấm nộp trước đó nhận **“Trang này dành cho ứng viên.”** Tải lại trang cho thấy phiên hiện tại là **Nhà tuyển dụng**; trước lần gửi thành công, HR kiểm tra đúng JD vẫn **0 hồ sơ**. Sau đăng xuất HR và đăng nhập lại ứng viên giả, nộp thành công đúng một đơn. Hiện tượng này chứng minh cần kiểm tra vai trò sau khi chuyển tài khoản, chưa đủ để kết luận nguyên nhân đổi phiên.

1. Nếu gặp thông báo này, dừng bấm nộp và tải lại để xem vai trò thật.
2. Đăng xuất, đăng nhập đúng ứng viên; kiểm tra **Đơn đã nộp** trước khi gửi lại để tránh trùng.
3. Khi chuyển sang HR để nghiệm thu, không đồng thời đăng nhập vai trò khác ở tab dùng chung phiên. Giữ ảnh lỗi trong hồ sơ troubleshooting, không thay bằng ảnh thành công giả.

### 7. Ca bổ sung: xác minh đủ hai vai trò trên cùng đơn giả

Ca thứ hai được duyệt riêng: tạo thêm **một ứng viên giả**, nộp **một PDF giả** vào tin demo hiện có, ngân sách phát sinh tối đa **0,10 USD**. Đây là giới hạn được duyệt, chưa phải chi phí đo được. Ca này dùng **Workshop Candidate E2E 2**; không ghép ID/thời gian của ca đầu ở mục 1–6.

| Trường đối chiếu | Ca thứ hai, 30/11/2026 |
| --- | --- |
| Application ID | `7b69c028785591b1fc2b9fe4d6a906b17b94f46fe8f75816ce9ee89918cfb04d` |
| Job / Candidate ID giả | `demo-machso-frontend-intern` / `c3f248fd-35b4-46fb-b2dd-83a509277144` |
| File key S3 | `cv/d80b5f02-31e2-4a14-a1f1-d1de17f6df35.pdf` |
| submittedAt / reviewedAt | `2026-11-30T07:19:35.370Z` / `2026-11-30T07:19:37.464Z` |
| HR chuyển trạng thái | `2026-11-30T07:30:28.527Z` = **14:30:28 giờ Việt Nam** |
| Kết quả ứng viên | **Đang xem xét**, **1 thông báo chưa đọc** |

1. Đăng nhập ứng viên giả thứ hai. Kiểm tra góc tài khoản là **Workshop Candidate E2E 2 / Ứng viên**, mở **Frontend Developer Intern / Mạch số Studio**. Không nộp lại bằng ca đầu.

![Ứng viên giả thứ hai đăng nhập đúng vai trò](../../../../images/jd-match-cv/e2e-2026-11-30/56-run2-candidate-signed-in.jpg)

2. Tại **Ứng tuyển vị trí này**, chọn `workshop-candidate-e2e.pdf` (2.925 bytes), kiểm tra tên file rồi bấm **Nộp CV** đúng một lần.

![PDF giả sẵn sàng trước khi gửi ca thứ hai](../../../../images/jd-match-cv/e2e-2026-11-30/57-run2-pdf-ready.jpg)

3. Mở **Đơn đã nộp**. Xác nhận đúng một đơn của tài khoản mới, đúng tin/file và mốc **Đã nộp**. Hai hồ sơ trên màn HR sau đó thuộc hai tài khoản giả khác nhau.

![Ca thứ hai có một đơn Đã nộp](../../../../images/jd-match-cv/e2e-2026-11-30/annotated/58-run2-application-submitted-annotated.jpg)

4. Trong **DynamoDB → PartiQL editor**, lọc index `scope` theo job và tên giả bằng truy vấn dưới, xác nhận kết quả đúng application ID ở bảng trên, bấm **Run → JSON view**. Đọc `value` dạng chuỗi JSON: `reviewState=completed`, `criteriaVersion=1`, snapshot 5 tiêu chí và hai timestamp ở bảng trên. Ảnh đầu bị cắt ngang; dùng manifest cùng nội dung Console đã đọc để đối chiếu đầy đủ, không suy các trường ngoài ảnh.

```sql
SELECT "key", "value" FROM "jd-match-cv-demo"."scope"
WHERE "scope" = 'job:demo-machso-frontend-intern'
AND contains("value", 'Workshop Candidate E2E 2')
```

![Ảnh Console ban đầu bị cắt ngang; đối chiếu manifest](../../../../images/jd-match-cv/e2e-2026-11-30/59-run2-dynamodb-review.jpg)

5. Đăng xuất ứng viên; đăng nhập HR có quyền. Chọn **Quản lý tuyển dụng → Frontend Developer Intern → Workshop Candidate E2E 2**. Mở **JavaScript**: có đoạn trích **Trang 1**, nhãn **Cần HR xác nhận**, điểm tổng **0/100**. Không xác nhận bằng chứng hoặc sửa điểm trong lượt thu này.

![HR đọc đánh giá của Workshop Candidate E2E 2](../../../../images/jd-match-cv/e2e-2026-11-30/60-run2-hr-review.jpg)

6. Tại **Trạng thái tuyển dụng**, chọn **Đang xem xét**. Chờ lưu, tải lại trang rồi chọn lại đúng JD và ứng viên. Lịch sử vẫn có **Đã nộp 14:19** và **Đang xem xét 14:30**, trước khi đổi vai trò.

![Trạng thái và lịch sử ca thứ hai giữ sau tải lại](../../../../images/jd-match-cv/e2e-2026-11-30/annotated/61-run2-hr-status-persisted-annotated.jpg)

7. Chạy lại truy vấn của bước 4. Đối chiếu `status="Đang xem xét"`, history chuyển `Đã nộp` sang `Đang xem xét`, role `recruiter`, `changedAt=2026-11-30T07:30:28.527Z`, request ID `08f844fe-e22f-4e3a-9c2b-97c6a83106b4`. Chuỗi JSON dài nằm trên một dòng; ảnh không hiển thị toàn bộ nội dung.

![Đúng application ca thứ hai trên DynamoDB sau HR cập nhật](../../../../images/jd-match-cv/e2e-2026-11-30/63-run2-dynamodb-status-history.jpg)

8. Đăng xuất HR; đăng nhập lại **đúng ứng viên thứ hai**. Chọn **Đơn đã nộp**. Quan sát tiến trình **Đang xem xét** và hộp **Thông báo trạng thái: 1 chưa đọc**, đúng tin, lúc **14:30 30/11/26**. Đây là xác minh trong tài khoản ứng viên, không chỉ là nhãn trên màn HR. Không coi thông báo trong ứng dụng là email/SNS hay cảnh báo sự cố CloudWatch.

![Ứng viên thứ hai thấy Đang xem xét và một thông báo](../../../../images/jd-match-cv/e2e-2026-11-30/annotated/62-run2-candidate-status-notification-annotated.jpg)

9. Trong **S3 → bucket CV → Objects**, mở đúng key ca thứ hai. **Properties** ghi Last modified **14:19:36 UTC+07**, **2.9 KB**, **SSE-S3**, `application/pdf`, ETag `30f3fd7a63279d33cf9ceffaca83daa7`, CRC32 `zzO+/w==`. Hai ca dùng cùng PDF nên checksum giống nhau; file key và thời gian khác nhau. Chưa có so byte từ file HR tải về.

![S3 object ca thứ hai, mã hóa và checksum](../../../../images/jd-match-cv/e2e-2026-11-30/64-run2-s3-object.jpg)

10. Mở **Lambda → jd-match-cv-demo-review → Monitor → View CloudWatch logs**. Chọn stream `2026/11/30/[$LATEST]6b563f9c56d14a7784a6a0de9cb126ff`. Đối chiếu START **07:19:36.375Z**, END/REPORT **07:19:37.605Z**, request ID `d970ef20-5004-4645-9088-79df38bac3c1`. Duration **1229.61 ms**, Billed **1698 ms**, Max Memory **118 MB**, Init **468.27 ms**. `reviewedAt` nằm trong cửa sổ invocation. Log không có application ID: chỉ tương quan thời gian/item, chưa có distributed trace. Chênh submittedAt/reviewedAt **2094 ms** là một quan sát, không phải benchmark.

![START END REPORT trong cửa sổ ca thứ hai](../../../../images/jd-match-cv/e2e-2026-11-30/65-run2-worker-log.jpg)

| Phạm vi ca thứ hai | Kết quả |
| --- | --- |
| Nộp PDF, thấy đơn, review hoàn tất | PASS theo UI và item Console |
| S3 đúng key, metadata/checksum | PASS phạm vi metadata/checksum |
| HR đọc review, đổi trạng thái, reload vẫn giữ | PASS |
| Ứng viên đăng nhập lại thấy mốc mới và thông báo | PASS |
| HR tải CV gốc | Chưa thử lại trong ca thứ hai; lỗi xác thực ca đầu chưa giải quyết |
| Quyền chéo công ty/tài khoản, tải, recovery | Chưa chạy |

**Luồng nộp PDF → review → HR cập nhật → ứng viên nhận trạng thái/thông báo đã có minh chứng thật. Toàn bộ nghiệm thu vẫn PARTIAL vì tải CV gốc còn lỗi.** Xem [manifest ca thứ hai](../../../../images/jd-match-cv/e2e-2026-11-30/run2-evidence-manifest.json) để đối chiếu ID, timestamp và SHA-256 từng ảnh. Hình chữ nhật đen chỉ che định danh AWS. Không lưu mật khẩu trong báo cáo.

### 8. Phạm vi E2E đã xác minh và còn thiếu

| Scenario | Kết quả thực tế |
| --- | --- |
| 01 — Candidate authentication | Đăng ký/đăng nhập ứng viên giả và xác nhận vai trò trên production; không công khai thông tin đăng nhập. |
| 02 — Candidate profile và CV library | **Chưa kiểm tra** sửa hồ sơ hoặc upload CV library độc lập. Bằng chứng hiện có là upload CV trực tiếp khi ứng tuyển. |
| 03 — Job search và application | JD công khai, chọn tin, nộp PDF và trạng thái đơn đã được kiểm tra. Bộ lọc nâng cao chưa được kiểm tra trong ca E2E này. |
| 04 — HR job management | HR chọn tin đã Published và đọc rubric/hồ sơ; chưa tạo tin hoặc sửa Company Profile trong ca này. |
| 05 — HR CV download | **FAIL** trong ca đầu: endpoint yêu cầu đăng nhập và file không tải được. Ca thứ hai không thử lại. |
| 06 — Matching và review worker | PDF tạo trạng thái `completed`; HR thấy trích dẫn/rubric. Chưa đo độ chính xác tuyển dụng; log được tương quan theo thời gian, không có trace ID xuyên dịch vụ. |
| 07 — Communication và notification | Trạng thái và thông báo trong ứng dụng đã thấy ở tài khoản ứng viên thứ hai; email/SNS không được kiểm tra. |
| 08 — Cross-role / authorization | Cùng đơn giả đã được xem ở candidate, HR, DynamoDB, S3 và worker. Truy cập trái phép, HR khác công ty và ứng viên khác chưa được kiểm tra. |

**Kết luận:** bộ ảnh hỗ trợ tái lập phần luồng đã quan sát, không phải nghiệm thu đầy đủ mọi chức năng. Để chuyển PARTIAL thành PASS, cần sửa và xác minh HR download, rồi chạy kiểm tra quyền bằng tài khoản giả được cấp phép; chưa thực hiện hai việc này trong lần cập nhật tài liệu.

### Tài liệu tham khảo

- [API tạo đơn và kiểm tra quyền](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/backend/api.mjs)
- [Worker review PDF](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/backend/review-worker.mjs)
- [Xem CloudWatch Logs của Lambda](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs-view.html)
