---
title: "Worklog Tuần 8"
date: 2026-11-08
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 8:

*	Xây dựng các detector cho link, email và file.
*	Thu thập mẫu kiểm thử và đo tỷ lệ false positive.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   |- Xây dựng link detector: HTTPS, host dạng IP, TLD rủi ro, từ khóa nhạy cảm và thủ thuật “@” trong URL. <br> - Thêm kiểm tra tên giả mạo thương hiệu (ví dụ paypa1), Punycode và link rút gọn. | 02/11/2026   | 02/11/2026      |<https://cloudjourney.awsfcaj.com/> |
| 3   |- Thêm tra cứu tuổi tên miền qua RDAP và kiểm tra chứng chỉ SSL. <br> - Theo dõi chuỗi redirect với giới hạn số bước và phát hiện redirect sang tên miền khác. <br> - Phát hiện form mật khẩu trên trang đích, kể cả form gửi dữ liệu sang tên miền khác. | 03/11/2026   | 03/11/2026      | ICANN RDAP |
| 4   |- Xây dựng email detector: đọc kết quả SPF, DKIM và DMARC từ header. <br> - Phát hiện giả mạo Reply-To, Return-Path và tên hiển thị. <br> - Thêm luật cho từ ngữ khẩn cấp, dụ dỗ và yêu cầu thông tin đăng nhập bằng tiếng Anh và tiếng Việt, so khớp không phân biệt dấu, và so sánh văn bản hiển thị của link với địa chỉ thật. | 04/11/2026   | 04/11/2026      | RFC 7489 (DMARC) |
| 5   |- Xây dựng file detector: SHA-256 và MD5, magic bytes so với phần mở rộng, đuôi kép và ký tự right-to-left override. <br> - Thêm các luật mẫu byte theo kiểu YARA và Shannon entropy cho file thực thi và script. <br> - Kiểm tra macro và remote template của Office, nội dung chủ động trong PDF, file thực thi bên trong file nén và form mật khẩu trong HTML. | 05/11/2026   | 05/11/2026      |<https://cloudjourney.awsfcaj.com/> |
| 6   |- Thu thập các mẫu link, email và file phishing rồi chạy qua các worker. <br> - Ghi nhận các false positive và false negative, liệt kê các việc cần tinh chỉnh. | 06/11/2026   | 06/11/2026      | <https://hcm-rules.awsfcaj.com/> |


### Kết quả đạt được tuần 8:

*	Xây dựng các detector hoạt động được cho link, email và file.
*	Hỗ trợ từ ngữ phishing tiếng Anh và tiếng Việt, có dấu và không dấu.
*	Dùng RDAP, phân tích redirect và kiểm tra trang đích cho link.
*	Xây dựng bộ mẫu kiểm thử và danh sách cần tinh chỉnh.


