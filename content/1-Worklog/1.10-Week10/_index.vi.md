---
title: "Worklog Tuần 10"
date: 2026-11-22
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 10:

*	Thêm các nguồn reputation bên ngoài và mức confidence.
*	Gia cố worker chống SSRF và bảo vệ API key.
*	Kiểm thử toàn hệ thống từ đầu đến cuối cùng frontend.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   |- Tích hợp VirusTotal, Google Safe Browsing, URLhaus và MalwareBazaar cho link và hash file. <br> - Xử lý hạn mức miễn phí (VirusTotal cho phép 4 request mỗi phút và 500 mỗi ngày) bằng key dự phòng và reserved concurrency thấp. <br> - Đăng ký abuse.ch Auth-Key, hiện là bắt buộc. | 16/11/2026   | 16/11/2026      |VirusTotal Docs; abuse.ch Docs|
| 3   |- Thêm mức confidence (HIGH, MEDIUM hoặc LOW) dựa trên số nguồn reputation trả lời được, và không bao giờ coi “không rõ” là “an toàn”.<br> - Không cache các kết quả có confidence LOW. <br> - Thêm mức trần điểm cho các dấu hiệu nghiêm trọng: khớp malware đặt điểm về 0, còn khớp Safe Browsing hoặc URLhaus giới hạn điểm tối đa 20. | 17/11/2026   | 17/11/2026      | <https://hcm-rules.awsfcaj.com/> |
| 4   |- Bảo vệ bộ tải URL khỏi SSRF: chặn địa chỉ IP nội bộ, chỉ cho phép các port 80, 443, 8080 và 8443, giới hạn số lần redirect. <br> - Kết nối tới địa chỉ IP đã được xác thực để chống DNS rebinding. <br> - Chuyển các API key từ biến môi trường sang SSM Parameter Store SecureString, trong đó biến môi trường được ưu tiên. | 18/11/2026   | 18/11/2026      | OWASP SSRF Prevention Cheat Sheet|
| 5   |- Tích hợp với frontend của nhóm: polling GET /scan/{job_id} mỗi 2 giây và upload file qua presigned URL. <br> - Chạy kiểm thử end-to-end với link, email và file phishing, kiểm tra điểm số và lý do. <br> - Chụp ảnh màn hình và quay video demo, che account ID và URL.| 19/11/2026   | 19/11/2026      | <https://cloudjourney.awsfcaj.com/> |
| 6   |- Xem lại log và metric trên CloudWatch của cả hai worker và đặt thời gian lưu log là 7 ngày. <br> - Xem lại quyền IAM: quyền SQS, DynamoDB, S3 và SSM giới hạn ở các tài nguyên cần thiết. <br> - Ghi lại các hạn chế đã biết của engine. | 20/11/2026   | 20/11/2026      | <https://cloudjourney.awsfcaj.com/> |


### Kết quả đạt được tuần 10:

*	Kết hợp phân tích cục bộ với bốn nguồn reputation bên ngoài.
*	Báo cáo mức confidence để việc thiếu câu trả lời không bao giờ trông như một kết quả an toàn.
*	Bảo vệ scanner khỏi SSRF và giữ API key ngoài code và biến môi trường.
*	Hoàn thành kiểm thử end-to-end với frontend và quay video demo.
*	Xem lại việc ghi log và quyền đặc quyền tối thiểu.



