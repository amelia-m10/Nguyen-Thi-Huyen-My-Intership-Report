---
title: "Worklog Tuần 5"
date: 2026-10-18
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 5:

*	Cùng nhóm chọn dự án cho workshop, xác định phạm vi và vai trò.
*	Nghiên cứu cách phát hiện phishing và những dịch vụ, nguồn dữ liệu có thể hỗ trợ.
*	Thiết kế kiến trúc và viết bản nháp đầu tiên của Proposal.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   |- Xem lại yêu cầu và tiêu chí đánh giá của Workshop. <br> - Cùng nhóm brainstorm ý tưởng dự án và chấm điểm theo giá trị, tính khả thi, mức phù hợp với Free Tier và hiệu quả demo. <br> - Chọn đề tài: AWS Phishing Detection Engine, hệ thống chấm Trust Score từ 0 đến 100 cho link, email và file đính kèm. <br> - Phân chia vai trò: hạ tầng, frontend, và các detection worker cùng Scoring Engine (phần của mình). | 12/10/2026   | 12/10/2026      |<https://hcm-rules.awsfcaj.com/> |
| 3   |- Nghiên cứu các dấu hiệu phishing của link: host dạng IP, TLD rủi ro, tên giả mạo thương hiệu, Punycode và tên miền mới đăng ký. <br> - Nghiên cứu các dấu hiệu của email: kết quả SPF, DKIM, DMARC, Reply-To không khớp và từ ngữ khẩn cấp hoặc yêu cầu thông tin đăng nhập. <br> - Nghiên cứu các dấu hiệu của file: đuôi kép, magic bytes, macro Office, nội dung chủ động trong PDF và entropy. | 13/10/2026   | 13/10/2026      | RFC 7208 (SPF), RFC 6376 (DKIM), RFC 7489 (DMARC) |
| 4   |- Xem các nguồn reputation miễn phí: VirusTotal, Google Safe Browsing, URLhaus và MalwareBazaar, cùng hạn mức của chúng. <br> - Chọn các dịch vụ AWS và viết lý do cho từng dịch vụ: API Gateway HTTP API, Lambda, SQS, DynamoDB, S3 và CloudWatch. <br> - Vẽ sơ đồ kiến trúc và đánh số luồng dữ liệu, với queue fast và file riêng biệt. | 14/10/2026   | 14/10/2026      | <https://cloudjourney.awsfcaj.com/> |
| 5   | - Soạn Proposal: Executive Summary, Problem Statement và Solution Architecture. | 15/10/2026   | 15/10/2026      | <https://hcm-rules.awsfcaj.com/> |
| 6   |- Soạn Proposal: Technical Implementation, Timeline, Budget, Risks và Expected Outcomes. <br> - Review bản nháp với mentor và nhóm, liệt kê các góp ý. | 16/10/2026   | 16/10/2026      | <https://hcm-rules.awsfcaj.com/> |


### Kết quả đạt được tuần 5:

*	Chọn và xác định phạm vi dự án với vai trò rõ ràng cho từng thành viên.
*	Hiểu các dấu hiệu phishing chính của link, email và file.
*	Hiểu các nguồn reputation miễn phí và giới hạn của chúng.
*	Hoàn thành sơ đồ kiến trúc và lý do chọn dịch vụ.
*	Hoàn thành bản nháp Proposal đầu tiên và thu thập góp ý.



