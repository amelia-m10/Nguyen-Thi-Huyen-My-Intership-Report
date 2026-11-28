---
title: "Sự kiện 1"
date: 2026-09-29
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Báo cáo tổng hợp: “AWS Cloud & AI Day 2026: HCMC Watch Party”

### Mục tiêu của sự kiện

AWS Cloud & AI Day là sự kiện kéo dài một ngày, mang kiến thức AWS, công nghệ cloud và các đổi mới về AI đến với lập trình viên, chuyên gia IT, lãnh đạo doanh nghiệp và những người yêu công nghệ. Tại HCMC Watch Party, tôi theo dõi sự kiện ở Hà Nội cùng các thực tập sinh khác.

Sự kiện cho thấy điện toán đám mây và AI có thể được áp dụng vào các vấn đề kinh doanh và kỹ thuật thực tế như thế nào. Các chủ đề chính gồm Agentic AI, phân tích dữ liệu, di chuyển lên cloud, giải pháp theo ngành và phát triển ứng dụng hiện đại. Đây cũng là cơ hội để nghe các chuyên gia AWS và khách hàng chia sẻ kinh nghiệm thực tế cùng các xu hướng hiện nay về cloud và AI.

### Diễn giả

- **H.E. Jennifer Wicks** — Đại sứ Hoa Kỳ tại Việt Nam
- **Dr. Werner Vogels** — CTO, Amazon.com
- **Eric Yeo** — Tổng Giám đốc quốc gia Malaysia, Việt Nam, Đông Dương, AWS
- **Mai Le** — Giám đốc Quản lý sản phẩm, Katalon
- **Dr. Jens Lottner** — Tổng Giám đốc điều hành, Techcombank

### Những điểm nổi bật

#### Agentic AI

Agentic AI là một trong những chủ đề lớn nhất của ngày hôm đó. Nó nói về AI không chỉ trả lời một câu hỏi đơn lẻ mà trở thành một phần của hệ thống giúp người dùng hoàn thành các tác vụ phức tạp hơn. Điều này thay đổi cách tôi hình dung về AI trong một ứng dụng: không chỉ là khung chat mà còn có thể là một thành phần trong một luồng công việc lớn hơn.

#### Phân tích dữ liệu

Các phiên về phân tích dữ liệu cho thấy dữ liệu là nền tảng của cả AI lẫn các ứng dụng kinh doanh. Một tổ chức cần thu thập, xử lý và phân tích dữ liệu đúng cách trước khi có thể thu được giá trị thực từ AI.

#### Di chuyển lên Cloud

Di chuyển lên cloud được trình bày như một cách chuyển hạ tầng và ứng dụng hiện có lên cloud, đồng thời cân nhắc khả năng mở rộng, chi phí, độ tin cậy và hiện đại hóa. Tôi hiểu rằng di chuyển không chỉ là chuyển máy chủ vào AWS. Các đội cũng nên quyết định xem ứng dụng có cần được hiện đại hóa trong quá trình đó hay không.

#### Phát triển ứng dụng hiện đại

Sự kiện giới thiệu các cách xây dựng ứng dụng hiện đại trên cloud, trong đó khả năng mở rộng, tính linh hoạt, tính sẵn sàng và việc dùng tài nguyên hiệu quả là một phần của thiết kế ngay từ đầu. Nắm được các nguyên tắc này giúp tôi chọn dịch vụ AWS cho một dự án cẩn thận hơn.

#### Giải pháp theo ngành

Các diễn giả đến từ những tổ chức thực tế cho thấy họ dùng cloud và AI trong thực tiễn như thế nào. Những ví dụ này cho thấy rõ công nghệ AWS không chỉ dành cho thử nghiệm mà giải quyết được các vấn đề thực tế ở nhiều ngành khác nhau.

### Những điều rút ra chính

#### Góc nhìn kỹ thuật

- Cloud là nền tảng của AI. AI cần sức mạnh tính toán, lưu trữ, mạng, bảo mật và hạ tầng có thể mở rộng, và các nền tảng như AWS cung cấp đủ những thứ đó.
- Agentic AI chuyển AI từ việc trả lời câu hỏi sang tham gia vào các luồng công việc của ứng dụng.
- Dữ liệu phải được thu thập và xử lý tốt trước khi AI hữu ích, nên chất lượng dữ liệu và data pipeline quan trọng không kém bản thân mô hình.

#### Tư duy thiết kế hệ thống

Bài học quan trọng nhất là phải hiểu bài toán kinh doanh trước khi chọn công nghệ. Thay vì chọn dịch vụ AWS trước, lập trình viên nên tự hỏi:

- Cần giải quyết vấn đề gì?
- Người dùng là ai?
- Cần những dữ liệu nào?
- Hệ thống phải đạt được điều gì?
- Có những ràng buộc kỹ thuật và kinh doanh nào?

Chỉ khi các câu trả lời này đã rõ thì mới chọn các dịch vụ cloud và AI.

#### Góc nhìn hiện đại hóa

Di chuyển lên cloud cũng là cơ hội để hiện đại hóa ứng dụng, chứ không chỉ sao chép nguyên kiến trúc cũ sang một nơi mới. Tùy trường hợp, điều này có thể là dùng các dịch vụ managed, công nghệ serverless, kiến trúc ứng dụng hiện đại và các khả năng AI.

### Áp dụng vào dự án FCAJ của tôi

Những ý tưởng từ sự kiện áp dụng trực tiếp vào dự án FCAJ của tôi, AWS Phishing Detection Engine. Đây là hệ thống serverless chấm cho link, email hoặc file một Trust Score từ 0 đến 100 kèm các lý do rõ ràng. Tôi phụ trách các detection worker và Scoring Engine.

Theo bài học bắt đầu từ vấn đề, tôi xác định nhu cầu trước: mọi người thường nhận được link, email hoặc tệp đính kèm đáng ngờ và cần một câu trả lời nhanh, dễ hiểu về việc nó có an toàn hay không. Từ yêu cầu đó, kiến trúc được suy ra như sau:

- **Amazon API Gateway** → nhận yêu cầu quét và trả kết quả
- **Amazon SQS** → tách rời yêu cầu khỏi việc phân tích, với các queue riêng cho quét nhanh và quét file
- **AWS Lambda** → chạy các detection worker và Scoring Engine
- **Amazon DynamoDB** → lưu các job quét và bộ nhớ đệm kết quả có TTL
- **Amazon S3** → nhận file người dùng tải lên qua presigned URL
- **AWS Systems Manager Parameter Store** → giữ API key của bên thứ ba ngoài mã nguồn

Sự kiện cũng khiến tôi suy nghĩ thêm về ba điểm cho dự án:

- **Dữ liệu**: các phiên về phân tích dữ liệu nhắc tôi rằng một kết luận chỉ tốt bằng dữ liệu đứng sau nó. Vì vậy engine kết hợp phân tích cục bộ với các nguồn reputation bên ngoài như VirusTotal, Google Safe Browsing, URLhaus và MalwareBazaar, đồng thời báo cáo mức confidence.
- **Vị trí của AI**: sau phần thảo luận về Agentic AI, tôi xem AI là một bước tiếp theo có thể làm, ví dụ để phân tích nội dung email hoặc giải thích kết quả bằng ngôn ngữ dễ hiểu. Hiện tại tôi giữ việc chấm điểm dựa trên luật vì người dùng cần tin và hiểu được kết luận, và mọi kết quả từ AI sẽ cần các guardrail rõ ràng.
- **Bảo mật và sử dụng dữ liệu có trách nhiệm**: dự án xử lý các link và file đáng ngờ có thể chứa thông tin nhạy cảm, nên tôi chú trọng chống SSRF, IAM role đặc quyền tối thiểu, API key lưu ngoài mã nguồn và cẩn trọng khi gửi file sang dịch vụ của bên thứ ba.

### Trải nghiệm sự kiện

#### Học hỏi từ các chuyên gia AWS

Sự kiện là cơ hội để tìm hiểu các diễn biến mới về cloud và AI trực tiếp từ các chuyên gia AWS và lãnh đạo trong ngành. Nghe các diễn giả có nền tảng khác nhau giúp tôi nhìn cloud và AI từ nhiều góc độ: công nghệ, kinh doanh và phát triển sản phẩm.

#### Khám phá các xu hướng AI hiện nay

Phần thảo luận về Agentic AI là phần thú vị nhất với tôi. Nó cho thấy vai trò của AI đang thay đổi. Thay vì chỉ xem AI là một chatbot, giờ tôi nghĩ nhiều hơn về việc AI có thể trở thành một phần của một luồng ứng dụng hoàn chỉnh.

#### Hiểu về việc doanh nghiệp áp dụng Cloud

Góc nhìn thực tế từ các công ty như Techcombank và Katalon cho thấy việc áp dụng cloud và AI không chỉ là một công việc kỹ thuật. Các tổ chức còn phải cân nhắc giá trị kinh doanh, bảo mật, khả năng mở rộng, chi phí và tác động lên các hệ thống hiện có.

#### Bài học rút ra

Bài học chính là cloud và AI nên được xem là công cụ để giải quyết các vấn đề thực tế, chứ không phải công nghệ để dùng chỉ vì nó mới. Sự kiện này thúc đẩy tôi tiếp cận dự án FCAJ theo một thứ tự thực tế hơn: hiểu rõ vấn đề và yêu cầu trước, rồi mới thiết kế kiến trúc và chọn các dịch vụ AWS.

#### Một số hình ảnh sự kiện

![alt text](5a10d735-9fec-49ed-a2b8-9dd12f545954-1.jpg)
![alt text](8b5dcf0f-e215-4134-9d40-8b96fd1afe28-1.jpg)
![alt text](e963fdb6-f8b6-40b4-8605-68310d83126d-1.jpg)

> Nhìn chung, sự kiện mang lại cho tôi nhiều hơn kiến thức mới về cloud và AI. Nó thay đổi cách tôi bắt đầu một dự án: từ chọn công cụ trước sang hiểu vấn đề trước.
