---
title: "Worklog Tuần 9"
date: 2026-11-15
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 9:

*	Xây dựng Scoring Engine và tái cấu trúc các worker thành các module dùng chung.
*	Làm pipeline đáng tin cậy và tinh chỉnh cấu hình Lambda, SQS.
*	Bao phủ engine bằng unit test.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   |- Xây dựng Scoring Engine với bảng RULES ánh xạ mỗi mã dấu hiệu sang điểm trừ, lý do và mức trần điểm. <br> - Chỉ tính mỗi dấu hiệu một lần và thêm mức trừ tối đa cho từng nhóm dấu hiệu để tránh trừ điểm quá tay. | 09/11/2026   | 09/11/2026      |<https://hcm-rules.awsfcaj.com/> |
| 3   |- Tái cấu trúc phiên bản đầu thành các module dùng chung để cả hai worker dùng lại cùng một code. <br> - Trả về các lý do bằng tiếng Việt cùng danh sách dấu hiệu cho thấy vì sao điểm thấp. <br> - Viết script build đóng gói một file zip triển khai cho cả hai worker. | 10/11/2026   | 10/11/2026      | <https://cloudjourney.awsfcaj.com/> |
| 4   |- Hiện thực chính sách lỗi: SCAN ERROR cho lỗi phân tích, retry kèm dead-letter queue cho lỗi lưu trữ. <br> - Làm cho việc xử lý có tính idempotent và đọc thời gian Lambda còn lại để chừa biên an toàn cho việc lưu kết quả. <br> - Kiểm tra dead-letter queue bằng một poison message. | 11/11/2026   | 11/11/2026      | <https://cloudjourney.awsfcaj.com/> |
| 5   |- Chuyển giá trị float sang Decimal trước khi ghi vào DynamoDB.<br> - Tinh chỉnh cấu hình: timeout 45 giây và 512 MB cho fast worker, 90 giây và 1024 MB cho file worker. <br> - Tăng SQS visibility timeout lên ít nhất sáu lần timeout của Lambda sau khi thấy message bị xử lý trùng. | 12/11/2026   | 12/11/2026      | <https://cloudjourney.awsfcaj.com/>|
| 6   |- Viết unit test cho code chấm điểm, link, email, file và pipeline, không cần mạng hay AWS. <br> - Chạy bộ test và sửa các lỗi phát hiện được. | 13/11/2026   | 13/11/2026      | Python unittest Docs |


### Kết quả đạt được tuần 9:

*	Xây dựng Scoring Engine dễ giải thích với điểm trừ, giới hạn theo nhóm và mức trần.
*	Dùng chung một codebase cho hai worker và đóng gói trong một file zip.
*	Làm pipeline idempotent với chính sách lỗi rõ ràng.
*	Tinh chỉnh cấu hình Lambda và SQS dựa trên hành vi quan sát được.
*	Đạt 113 unit test chạy trong khoảng một giây.



