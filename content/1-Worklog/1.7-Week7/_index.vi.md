---
title: "Worklog Tuần 7"
date: 2026-11-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 7:

*	Cùng nhóm dựng nền tảng AWS: bảng, queue và bucket.
*	Kiểm tra luồng ingest từ đầu đến cuối.
*	Xây dựng phiên bản đầu tiên của các detection worker.
*	Học hỏi từ sự kiện cộng đồng về kiến trúc cloud, serverless và hệ thống bất đồng bộ với SQS.


### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   |- Xem lại cảnh báo budget và mức sử dụng Free Tier hiện tại. <br> - Xác nhận Region của dự án: ap-southeast-1 (Singapore). <br> - Tạo bảng jobs và cache với provisioned capacity 5 RCU và 5 WCU, bật TTL. | 26/10/2026   | 26/10/2026      | <https://cloudjourney.awsfcaj.com/>|
| 3   |- Tạo fast queue, file queue và dead-letter queue với redrive policy. <br> - Tạo bucket raw uploads có CORS và lifecycle rule, cùng bucket reports. <br> - Kiểm tra việc upload bằng presigned URL với curl. | 27/10/2026   | 27/10/2026      |<https://cloudjourney.awsfcaj.com/>|
| 4   |- Xem lại ingest Lambda: băm payload bằng SHA-256, tra cache, tạo job và chuyển vào đúng queue. <br> - Kiểm tra route POST /scan với các request mẫu và xác minh message đến được các queue. | 28/10/2026   | 28/10/2026      | <https://cloudjourney.awsfcaj.com/>|
| 5   |- Dựng project cục bộ cho detection engine với các thư mục cho code dùng chung, detector và test. <br> - Viết scan_local.py để chạy detector trên laptop mà không cần AWS. <br> - Viết pipeline đầu tiên đọc các SQS record và lưu kết quả. | 29/10/2026   | 29/10/2026      | <https://cloudjourney.awsfcaj.com/> |
| 6   |- Viết phiên bản đầu tiên của fast worker (từ khóa URL, TLD rủi ro và kiểm tra HTTPS) và file worker. <br> - Deploy cả hai thành hàm Lambda với SQS trigger và batch size 1. <br> - Chạy smoke test và sửa các lỗi IAM gặp phải. | 30/10/2026   | 30/10/2026      |<https://cloudjourney.awsfcaj.com/> |
| 7   |- Tham dự sự kiện “AWS Cloud Architecture, Software Factories, and Career Growth”. <br> - Theo dõi các phiên kỹ thuật: xây dựng software factory ở quy mô lớn, AWS Lambda Web Functions (multi-concurrency và Active CPU Billing) và hệ thống bất đồng bộ với Amazon SQS. <br> - Theo dõi các phiên về nghề nghiệp: chuẩn bị bước vào ngành cloud, hành trình thực tập AWS 3 tháng và cách bắt đầu đóng góp cho open source. <br> - Ghi chú các điểm rút ra và liên hệ với dự án: lựa chọn giữa xử lý đồng bộ và xử lý tách rời qua queue, cùng thiết kế SQS của các detection worker. | 31/10/2026   | 31/10/2026      |Sự kiện: AWS Cloud Architecture, Software Factories, and Career Growth|


### Kết quả đạt được tuần 7:

*	Tạo bảng, queue và bucket cho dự án.
*	Xác minh ingest tạo job và chuyển message đúng chỗ.
*	Chạy detector cục bộ mà không cần AWS.
*	Deploy phiên bản chạy được đầu tiên của cả hai worker.
*	Tham dự sự kiện về kiến trúc cloud, software factory và phát triển nghề nghiệp.



