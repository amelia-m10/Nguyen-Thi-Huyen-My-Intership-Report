---
title: "Worklog Tuần 6"
date: 2026-10-25
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 6:

*	Thiết kế mô hình dữ liệu và API contract.
*	Thiết kế Scoring Engine và các module detector.
*	Thiết kế cách xử lý lỗi và phân quyền IAM.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   |- Thiết kế bảng PhishingScanJobs: job_id, status, type, result và expires_at làm TTL 7 ngày. <br> - Thiết kế bảng PhishingScanCache: hash SHA-256 của đối tượng quét làm khóa và TTL 24 giờ. <br> - Định nghĩa các trạng thái job: PENDING, PROCESSING và COMPLETED. | 19/10/2026   | 19/10/2026      |<https://cloudjourney.awsfcaj.com/> |
| 3   |- Thiết kế API: POST /scan cho link, email và file, và GET /scan/{job_id} để lấy trạng thái và kết quả. <br> - Thiết kế luồng file: client nhận presigned PUT URL và upload thẳng lên S3. <br>  - Định nghĩa định dạng kết quả: trust_score, risk_level, reasons và details. | 20/10/2026   | 20/10/2026      | <https://cloudjourney.awsfcaj.com/> |
| 4   |- Thiết kế Scoring Engine: bắt đầu từ 100 điểm và trừ điểm cho từng dấu hiệu. <br> - Định nghĩa các mức rủi ro: từ 80 trở lên là SAFE, 50 đến 79 là SUSPICIOUS và dưới 50 là DANGEROUS. <br> - Yêu cầu mọi điểm số đều đi kèm lý do dễ hiểu. | 21/10/2026   | 21/10/2026      | <https://hcm-rules.awsfcaj.com/> |
| 5   |- Thiết kế các module detector cho link, email và file, liệt kê các dấu hiệu mỗi module báo cáo. <br> - Quyết định detector chỉ báo cáo phát hiện còn engine là nơi duy nhất quyết định số điểm, để việc tinh chỉnh chỉ diễn ra ở một chỗ. | 22/10/2026   | 22/10/2026      |<https://hcm-rules.awsfcaj.com/> |
| 6   |- Thiết kế chính sách lỗi: lỗi phân tích trở thành kết quả SCAN ERROR, còn lỗi lưu trữ được SQS retry rồi chuyển vào dead-letter queue.<br> - Làm cho việc xử lý message có tính idempotent để message bị gửi lại sẽ được bỏ qua. <br> - Lên kế hoạch IAM role đặc quyền tối thiểu cho từng hàm Lambda. | 23/10/2026   | 23/10/2026      | <https://cloudjourney.awsfcaj.com/> |


### Kết quả đạt được tuần 6:

* Thiết kế bảng jobs và cache với TTL cùng luồng trạng thái của job.
*	Định nghĩa API contract, bao gồm luồng upload bằng presigned URL.
*	Thiết kế mô hình chấm điểm dễ giải thích với các mức rủi ro rõ ràng.
*	Tách phần phát hiện khỏi phần chấm điểm trong thiết kế.
*	Định nghĩa cách xử lý lỗi và kế hoạch IAM.



