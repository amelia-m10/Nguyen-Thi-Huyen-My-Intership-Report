---
title: "Worklog Tuần 11"
date: 2026-11-26
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 11:

*	Hoàn thiện tài liệu kỹ thuật, Proposal và Workshop, gồm bản ước tính chi phí và phần ánh xạ Well-Architected.
*	Tìm hiểu các cải tiến tiếp theo về phát hiện, bảo mật và quản lý người dùng.
*	Chuẩn bị demo cuối, hoàn tất mọi sản phẩm của kỳ thực tập và dọn dẹp tài nguyên.


### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   |- Viết tài liệu cho các detection worker và Scoring Engine, gồm bảng luật, cấu hình Lambda và các biến môi trường. <br> - Cập nhật Proposal: sơ đồ kiến trúc, bảng dịch vụ kèm lý do và bảng rủi ro mở rộng. <br> - Ghi lại các hạn chế đã biết: chưa có ClamAV trong Lambda runtime mặc định, luật kiểu YARA còn đơn giản, phân tích văn bản dựa trên luật và độ phủ RDAP chưa đầy đủ. | 23/11/2026   | 23/11/2026      |<https://hcm-rules.awsfcaj.com/>|
| 3   |- Lập bản ước tính bằng AWS Pricing Calculator cho ap-southeast-1 và kiểm tra phần miễn phí nào là vĩnh viễn, phần nào chỉ kéo dài 12 tháng. <br> - Cập nhật Workshop: phần ánh xạ Well-Architected, phần tối ưu chi phí, bản ước tính và bằng chứng giám sát. <br> - Tìm hiểu các cải tiến tiếp theo: Lambda container image để chạy ClamAV, yara-python thay các luật mẫu byte đơn giản, và Amazon Cognito cho đăng nhập và trang lịch sử quét. <br> - Tìm hiểu API Gateway throttling, AWS WAF và giới hạn CORS theo origin của website, rồi viết phần future work của Workshop. | 24/11/2026   | 24/11/2026      | <https://cloudjourney.awsfcaj.com/>|
| 4   |- Chạy thử demo cuối từ đầu đến cuối với một mẫu link, email và file, sửa các lỗi nhỏ phát hiện được. <br> - Quay video demo cuối. <br> - Chuẩn bị bài thuyết trình và phần hỏi đáp, nhất là về Scoring Engine, cách xử lý lỗi và chi phí. | 25/11/2026   | 25/11/2026      | <https://hcm-rules.awsfcaj.com/> |
| 5   |- Hoàn thành Self-Assessment. <br> - Kiểm tra checklist kỳ thực tập: điểm danh, ảnh check-in sự kiện và Worklog. <br> - Nhờ mentor review Proposal và Workshop và ghi lại các góp ý. | 26/11/2026   | 26/11/2026      | <https://hcm-rules.awsfcaj.com/> |
| 6   |- Kiểm tra cuối tất cả sản phẩm: Worklog (tuần 1-11), Proposal, Workshop và Self-Assessment. <br> - Sau buổi demo cuối, dọn dẹp: API Gateway, các hàm Lambda và log group, SQS queue, bảng DynamoDB, S3 bucket, SSM parameter và IAM role, thu hồi các API key của bên thứ ba, và xác minh trong Billing và Free Tier usage rằng không còn tài nguyên nào đang chạy. | 27/11/2026   | 27/11/2026      | <https://hcm-rules.awsfcaj.com/> |


### Kết quả đạt được tuần 11:

*	Hoàn thành tài liệu engine với bảng luật, cấu hình và hạn chế.
*	Hoàn thành Proposal và Workshop với kiến trúc, lý do, rủi ro, ước tính chi phí và hướng phát triển.
*	Hiểu phần miễn phí nào của Free Tier là vĩnh viễn và phần nào hết hạn.
*	Hiểu các bước tiếp theo để phát hiện và bảo mật mạnh hơn: ClamAV, YARA thật, xác thực, throttling và CORS chặt hơn.
*	Hoàn thành video demo, Self-Assessment và buổi review cuối, rồi dọn dẹp tài nguyên.



