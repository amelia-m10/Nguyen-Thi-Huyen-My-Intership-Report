---
title: "Worklog Tuần 3"
date: 2026-10-04
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 3:

*	Thiết kế mạng cơ bản với Amazon VPC.
*	So sánh cơ sở dữ liệu quan hệ và NoSQL, chọn loại phù hợp cho từng trường hợp.
*	Chạy đoạn code serverless đầu tiên với AWS Lambda.
*	Học hỏi từ các sự kiện AWS dành cho cộng đồng FCAJ.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Tìm hiểu các thành phần của VPC: quy hoạch CIDR, subnet, route table, Internet Gateway và NAT Gateway. <br> - So sánh security group (stateful) với network ACL (stateless). <br> - Vẽ thiết kế hai AZ với public subnet và private subnet. <br> - Tìm hiểu việc Lambda mặc định chạy ngoài VPC, và hàm đặt trong private subnet cần NAT Gateway để ra internet.                                                                                     | 28/09/2026   | 28/09/2026      |<https://cloudjourney.awsfcaj.com/> |
| 3   | - Tham dự AWS Cloud Day and AI Day Hanoi - Watch Party (08:00, tầng 26, Bitexco Tower, TP. Hồ Chí Minh).<br> - Theo dõi các phiên về cloud và AI trên AWS. <br> - Ghi chú các dịch vụ và use case có thể phù hợp với dự án của nhóm.                                           | 29/09/2026   | 29/09/2026      |Sự kiện: AWS Cloud Day and AI Day Hanoi - Watch Party |
| 4   | - So sánh Amazon RDS với DynamoDB theo access pattern, khả năng mở rộng và mô hình chi phí. <br> - Tìm hiểu partition key, sort key, item và capacity mode của DynamoDB. <br> - Tạo một bảng và thêm vài item trên console.| 30/09/2026   | 30/09/2026      | <https://cloudjourney.awsfcaj.com/> |
| 5   | - Tìm hiểu mô hình serverless và event-driven. <br> - Tạo hàm Lambda Python đầu tiên và chạy với test event. <br> - Đọc log trong CloudWatch và xem lại execution role.                | 01/10/2026   | 01/10/2026      | <https://cloudjourney.awsfcaj.com/> |
| 6   | - Xây dựng một bài lab nhỏ: hàm Lambda ghi một item thử nghiệm vào bảng DynamoDB, với execution role chỉ giới hạn trên bảng đó. <br> - Kiểm tra với nhiều test event khác nhau và xem item cùng log. <br> - Xóa tài nguyên lab và tóm tắt ghi chú của tuần.  | 02/10/2026   | 02/10/2026      |<https://cloudjourney.awsfcaj.com/>|


### Kết quả đạt được tuần 3:

*	Thiết kế bố cục VPC hai AZ với subnet và định tuyến.
*	Giải thích sự khác nhau giữa security group và network ACL.
*	Chọn giữa RDS và DynamoDB dựa trên access pattern.
*	Tạo bảng DynamoDB và hàm Lambda đầu tiên.
*	Tham dự AWS Cloud Day and AI Day Hanoi - Watch Party.
*	Hoàn thành bài lab Lambda ghi vào DynamoDB với execution role đặc quyền tối thiểu.
*	Biết khi nào một hàm Lambda cần VPC và chi phí mạng đi kèm.



