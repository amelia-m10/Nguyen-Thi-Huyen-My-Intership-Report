---
title: "Worklog Tuần 4"
date: 2026-10-11
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 4:

*	Hiểu sâu về cấu hình Lambda.
*	Tìm hiểu Amazon SQS: visibility timeout, long polling và dead-letter queue.
*	Tìm hiểu S3 presigned URL, lifecycle rule và DynamoDB TTL.
*	Xây dựng một pipeline bất đồng bộ nhỏ từ đầu đến cuối.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Học handler, biến môi trường, memory, timeout, concurrency và cold start của Lambda. <br> - So sánh gọi đồng bộ và bất đồng bộ, và tìm hiểu cách SQS event source mapping dùng batch size. <br> - Điều chỉnh memory và timeout của một hàm thử nghiệm và so sánh metric Duration.                                                                                         | 05/10/2026   | 05/10/2026      |<https://cloudjourney.awsfcaj.com/> |
| 3   | - Tìm hiểu SQS standard queue, visibility timeout, long polling và thời gian lưu giữ message.<br> - Tạo queue kèm dead-letter queue và redrive policy với maxReceiveCount. <br> - Gửi và nhận message bằng boto3 và quan sát message lỗi chuyển sang dead-letter queue.                                             | 06/10/2026   | 06/10/2026      | <https://cloudjourney.awsfcaj.com/> |
| 4   | - Tìm hiểu cách presigned PUT URL cho phép trình duyệt upload thẳng lên bucket riêng tư, và cách thời hạn của link hoạt động. <br> - Upload file lên bucket riêng tư qua presigned URL bằng curl và cấu hình CORS cho việc upload từ trình duyệt. <br> - Thêm lifecycle rule tự động xóa các object cũ. | 07/10/2026   | 07/10/2026      | <https://cloudjourney.awsfcaj.com/>  |
| 5   | - Tìm hiểu DynamoDB TTL, update expression và vì sao boto3 cần Decimal thay vì float. <br> - Tạo bảng jobs có thuộc tính TTL và cập nhật trạng thái của một item bằng UpdateItem. <br> - Tạo CloudWatch alarm theo số message đang hiển thị trong dead-letter queue.                  | 08/10/2026   | 08/10/2026      | <https://cloudjourney.awsfcaj.com/>  |
| 6   | - Xây dựng mini lab: HTTP API → Lambda (đưa vào queue) → SQS → Lambda (worker) → DynamoDB. <br> - Kiểm tra bằng curl, đọc log và sửa các lỗi phân quyền gặp phải. <br> - Dọn dẹp tài nguyên.                                                                                        | 09/10/2026   | 09/10/2026      | <https://cloudjourney.awsfcaj.com/>  |


### Kết quả đạt được tuần 4:

* Cấu hình memory, timeout và SQS batch size cho Lambda có lý do rõ ràng.
* Giải thích visibility timeout và dùng dead-letter queue để cô lập message lỗi.
* Upload file trực tiếp lên S3 bằng presigned URL và tự động xóa file cũ bằng lifecycle rule.
* Dùng DynamoDB TTL và nắm quy tắc chuyển float sang Decimal.
* Hoàn thành bài lab bất đồng bộ API → queue → worker → database.


