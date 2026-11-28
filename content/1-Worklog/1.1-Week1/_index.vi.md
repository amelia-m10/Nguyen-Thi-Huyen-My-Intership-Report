---
title: "Worklog Tuần 1"
date: 2026-09-20
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---


### Mục tiêu tuần 1:

* Làm quen với đội ngũ FCAJ, các mentor, cùng quy định và sản phẩm đầu ra của kỳ thực tập.
* Hiểu các khái niệm điện toán đám mây và cách tổ chức hạ tầng toàn cầu của AWS.
* Tạo tài khoản AWS an toàn và chuẩn bị công cụ thực hành: Console và AWS CLI.
* Hiểu cách tính phí của AWS và thiết lập kiểm soát chi phí ngay từ đầu.
* Biết nơi tìm trợ giúp: tài liệu AWS, AWS Support và AWS re:Post.
* Hiểu vì sao bảo mật tài khoản quan trọng, kể cả việc credential bị phishing dẫn đến sự cố trên cloud như thế nào.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Tham gia buổi định hướng của FCAJ và gặp gỡ các mentor cùng các bạn trong nhóm. <br> - Đọc quy định, lịch trình và các sản phẩm cần nộp của kỳ thực tập: Worklog, Proposal, Workshop, Blog và Self-Assessment. <br> - Tạo thư mục ghi chú và thói quen viết báo cáo hằng tuần.                                                                                            | 14/09/2026   | 14/09/2026      |<https://hcm-rules.awsfcaj.com/> |
| 3   | - Tìm hiểu các mô hình dịch vụ đám mây (IaaS, PaaS, SaaS) và Mô hình trách nhiệm chia sẻ (Shared Responsibility Model) của AWS. <br> - Tìm hiểu Region, Availability Zone, edge location và cách chọn Region. <br> -Hệ thống các nhóm dịch vụ cốt lõi: Compute, Storage, Networking, Database, Security và Management.                                             | 15/09/2026   | 15/09/2026      | <https://cloudjourney.awsfcaj.com/> |
| 4   | - Tạo tài khoản AWS và bảo vệ root user bằng MFA. <br> - Đọc về việc credential bị đánh cắp hoặc bị phishing là nguyên nhân hàng đầu khiến tài khoản cloud bị xâm phạm, và vì sao MFA quan trọng. <br> - Tạo IAM admin user để làm việc hằng ngày và không dùng root user nữa. <br> - Cài AWS CLI v2, cấu hình named profile và kiểm tra bằng aws sts get-caller-identity.  | 16/09/2026   | 16/09/2026      | <https://cloudjourney.awsfcaj.com/>|
| 5   | - Tìm hiểu mô hình trả theo mức sử dụng, Free Tier và các yếu tố chính tạo ra chi phí: giờ tính toán, lưu trữ và truyền dữ liệu. <br> - Tạo budget chi phí hằng tháng với email cảnh báo ở mức 50%, 80% và 100% hạn mức. <br> - Khám phá trang Billing và Cost Explorer lần đầu.                | 17/09/2026   | 17/09/2026      |<https://cloudjourney.awsfcaj.com/>|
| 6   | - So sánh các gói AWS Support và tìm hiểu cách mở support case. <br> - Tìm hiểu nơi tra cứu: tài liệu AWS, re:Post và tổng quan Well-Architected Framework. <br> - Tóm tắt ghi chú của tuần thành một bản cheat sheet một trang.                                                                                      | 18/09/2026   | 18/09/2026      | <https://cloudjourney.awsfcaj.com/> |


### Kết quả đạt được tuần 1:

*	Hiểu quy định FCAJ, các sản phẩm cần nộp và thói quen báo cáo hằng tuần.
*	Giải thích được các mô hình dịch vụ đám mây chính và Shared Responsibility Model.
*	Hiểu Region, Availability Zone và cách chọn Region.
*	Tạo tài khoản an toàn với MFA cho root và một IAM admin user riêng.
*	Cài đặt và cấu hình AWS CLI v2, kiểm tra danh tính từ terminal.
*	Thiết lập budget hằng tháng với cảnh báo theo ngưỡng.
*	Biết các lựa chọn hỗ trợ và nơi tìm trợ giúp.
*	Hiểu vì sao MFA bảo vệ tài khoản ngay cả khi mật khẩu bị phishing.



