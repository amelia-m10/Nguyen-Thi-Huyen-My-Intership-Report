---
title: "Worklog Tuần 2"
date: 2026-09-27
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 2:

*	Áp dụng nguyên tắc đặc quyền tối thiểu với IAM user, group, role và policy.
*	Tìm hiểu Amazon S3 và thực hành lưu trữ, xuất bản nội dung tĩnh một cách an toàn.
*	Tìm hiểu kiến thức cơ bản về Amazon EC2 và chạy một máy chủ trong phạm vi Free Tier.
*	Hình thành thói quen dọn dẹp tài nguyên sau mỗi bài lab.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Học các loại identity trong IAM và cấu trúc của policy JSON: Effect, Action, Resource và Condition. <br> - Tìm hiểu cách policy được đánh giá: explicit deny luôn thắng allow. <br> - Xem lại các best practice bảo mật của IAM.                                                                                        | 21/09/2026   | 21/09/2026      | <https://cloudjourney.awsfcaj.com/> |
| 3   | - Tạo group dev-readonly và gắn một AWS managed policy. <br> - Viết custom policy chỉ cho phép truy cập một prefix của S3 và kiểm tra bằng IAM Policy Simulator. <br> - Assume một IAM role từ CLI bằng STS và xem các temporary credentials.                                             | 22/09/2026   | 22/09/2026      | <https://cloudjourney.awsfcaj.com/>  |
| 4   | - Tìm hiểu S3 bucket, object, storage class, versioning và Block Public Access. <br> - Tạo bucket, upload file từ console và bằng aws s3 sync, bật versioning. <br> - Xuất bản một trang tĩnh nhỏ và xem lại bucket policy cần thiết. <br> - Tạo presigned URL cho một object riêng tư và kiểm tra link ngừng hoạt động sau khi hết hạn.  | 23/09/2026   | 23/09/2026      | <https://cloudjourney.awsfcaj.com/> |
| 5   | - Tìm hiểu instance type, AMI, key pair, security group và EBS volume của EC2. <br> - Chạy một instance đủ điều kiện Free Tier, cài web server bằng user data script và chỉ mở port cần thiết.<br> - Kết nối qua SSH, kiểm tra trang trên trình duyệt rồi terminate instance.                   | 24/09/2026   | 24/09/2026      |<https://cloudjourney.awsfcaj.com/>|
| 6   | - Xem lại các bài lab trong tuần và ghi chú ngắn cho từng dịch vụ. <br> - Kiểm tra mức sử dụng Free Tier và cảnh báo budget. <br> - Xóa mọi tài nguyên lab đã tạo trong tuần: bucket, instance, volume và các IAM entity thử nghiệm.                                                                                       | 25/09/2026   | 25/09/2026     |<https://cloudjourney.awsfcaj.com/>|


### Kết quả đạt được tuần 2:

*	Viết và kiểm tra custom policy theo đặc quyền tối thiểu bằng Policy Simulator.
*	Dùng STS để assume role và làm việc với temporary credentials.
*	Tạo S3 bucket có versioning và xuất bản trang tĩnh.
*	Chạy, truy cập và terminate EC2 instance trong phạm vi Free Tier.
*	Dọn dẹp toàn bộ tài nguyên lab và xác nhận mức sử dụng trong Billing.
*	Chia sẻ object S3 riêng tư an toàn bằng presigned URL.



