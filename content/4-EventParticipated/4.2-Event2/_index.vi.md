---
title: "Sự kiện 2"
date: 2026-11-01
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

{{% notice warning %}}
⚠️ **Lưu ý:** Thông tin dưới đây chỉ mang tính tham khảo. Vui lòng **không sao chép nguyên văn** vào báo cáo của bạn, bao gồm cả phần cảnh báo này.
{{% /notice %}}

# Báo cáo tổng hợp: “AWS Cloud Architecture, Software Factories, and Career Growth”

### Mục tiêu của sự kiện

Sự kiện được thiết kế để mang đến cho người tham dự cái nhìn toàn diện về phát triển cloud hiện đại, từ các thực hành tốt về kiến trúc và điện toán serverless đến những bài học thực tế của các đội kỹ thuật xây dựng hệ thống ở quy mô lớn. Ngoài nội dung kỹ thuật, các phiên còn chia sẻ góc nhìn về nghề nghiệp: cách đi qua kỳ thực tập trong ngành cloud, vượt qua giai đoạn chuyển tiếp từ trường học sang môi trường làm việc, và đóng góp hiệu quả cho các dự án mã nguồn mở.

### Diễn giả

- **Thinh Nguyen** — SYL Solution
- **Henry Duc Bui** — CloudThinker
- **Hung Tran** — NAB
- **Dao Luong** — FCAJ
- **Khang Duong** — FCAJ
- **Tuan Tran** — FCAJ

### Những điểm nổi bật

#### Xây dựng Software Factory ở quy mô lớn

Phiên mở đầu giới thiệu khái niệm “software factory”, một cách tiếp cận có hệ thống để mở rộng quy mô phát triển phần mềm giữa các đội kỹ thuật. Buổi thảo luận nhấn mạnh rằng sự phát triển bền vững của các dự án phần mềm cần nhiều hơn code sạch: nó đòi hỏi quy trình làm việc được chuẩn hóa, pipeline tự động hóa và kiến thức được tích lũy từ các đội có kinh nghiệm doanh nghiệp thực tế. Phiên này giúp tôi hình dung rõ hơn sự xuất sắc trong kỹ thuật trông như thế nào, vượt ra ngoài phạm vi từng dự án riêng lẻ.

#### Thu hẹp khoảng cách giữa giáo dục và doanh nghiệp

Phiên này đưa ra đánh giá thẳng thắn về những điều sinh viên tốt nghiệp sẵn sàng làm việc với cloud cần có. Thông điệp chính là chỉ đào tạo ở trường đại học thôi là chưa đủ: kinh nghiệm thực hành qua các dự án cá nhân, chứng chỉ cloud và các sự kiện trong ngành mới giúp thu hẹp khoảng cách giữa kiến thức học thuật và kỳ vọng thực tế của doanh nghiệp.

#### Nhìn lại Serverless với AWS Lambda

Điểm nhấn kỹ thuật của sự kiện là phiên chuyên sâu về AWS Lambda Web Functions. Diễn giả trình bày cách hỗ trợ HTTP gốc (native) và multi-concurrency 128 request đang thay đổi bức tranh serverless. Qua các bài benchmark hiệu năng trực tiếp so sánh Lambda với Docker trên EC2/ECS, tôi hiểu rõ hơn việc loại bỏ chi phí phát sinh từ adapter và tận dụng Active CPU Billing có thể cải thiện đáng kể cả độ trễ lẫn hiệu quả chi phí.

#### Xây dựng hệ thống bất đồng bộ với Amazon SQS

Phiên này tìm hiểu vị trí của Amazon SQS trong kiến trúc cloud hiện đại. Diễn giả giải thích tầm quan trọng của việc tách rời các dịch vụ qua nhắn tin bất đồng bộ và trình bày các design pattern cụ thể để triển khai SQS trong hệ thống production. Phiên này thay đổi cách tôi nghĩ về giao tiếp giữa các dịch vụ và độ tin cậy của hệ thống khi chịu tải.

#### Phát triển nghề nghiệp: Thực tập và đóng góp mã nguồn mở

Phần về nghề nghiệp của sự kiện đặc biệt cuốn hút. Một diễn giả chia sẻ trải nghiệm trực tiếp từ kỳ thực tập AWS 3 tháng, nêu chi tiết cách các dịch vụ AWS được áp dụng vào các bài toán kinh doanh thực tế. Một phiên khác về đóng góp mã nguồn mở đưa ra lộ trình thực tế để thực hiện đóng góp đầu tiên, duy trì thói quen này và dùng nó như chất xúc tác cho sự nghiệp.

### Những điều rút ra chính

#### Góc nhìn kỹ thuật

- Serverless đang phát triển nhanh. Multi-concurrency và Active CPU Billing của AWS Lambda đang biến nó thành lựa chọn thay thế mạnh cho việc triển khai dựa trên container trong nhiều tình huống.
- Kiến trúc tách rời dùng Amazon SQS là thiết yếu để xây dựng hệ thống cloud đáng tin cậy, có thể mở rộng và xử lý được tải biến động mà không bị nghẽn.
- Mở rộng phát triển phần mềm hiệu quả nghĩa là áp dụng các thực hành kỹ thuật được chuẩn hóa, chứ không chỉ viết code của từng cá nhân tốt hơn.

#### Tư duy thiết kế hệ thống

Các phiên về kiến trúc củng cố một nguyên tắc chính: chọn đúng mô hình tính toán và mô hình nhắn tin cũng quan trọng không kém việc hiện thực. Với bất kỳ workload cloud nào, quyết định cơ bản là tác vụ phù hợp hơn với xử lý đồng bộ (qua một hàm Lambda đã được tối ưu) hay bất đồng bộ (qua một SQS queue tách rời). Chọn sai sẽ dẫn đến nghẽn hiệu năng và các vấn đề về độ tin cậy.

#### Góc nhìn nghề nghiệp

Sự kiện cho thấy rõ rằng bước vào ngành cloud cần nhiều hơn việc đọc tài liệu. Thực tập, dự án thực hành và đóng góp mã nguồn mở là những thứ giúp ứng viên nổi bật. “Build in public” và thể hiện sản phẩm thực ngày càng là điều nhà tuyển dụng tìm kiếm.

### Áp dụng vào dự án FCAJ của tôi

Những hiểu biết từ sự kiện này áp dụng trực tiếp vào dự án FCAJ của tôi: AWS Serverless Legal RAG Assistant. Tôi đã dựng xong stack cốt lõi với Amazon Bedrock Knowledge Bases, API Gateway, DynamoDB và frontend React trên S3. Tuy nhiên, các phiên về Lambda và SQS mở ra những hướng tối ưu mới:

- **Tối ưu Lambda**: legal-ai-chat-lambda của tôi xử lý các request từ API Gateway. Hiểu về multi-concurrency và Active CPU Billing giúp tôi lên kế hoạch quản lý chi phí thực thi và độ trễ khi nhiều người dùng truy vấn trợ lý cùng lúc.
- **SQS cho việc nạp tài liệu**: Hiện các tài liệu pháp lý nằm trong bucket S3 fcaj-raw-docs trước khi được xử lý. Phiên về SQS gợi ý tôi tách rời pipeline này bằng cách chèn một queue giữa S3 và dịch vụ xử lý. Điều này cho phép hệ thống tiếp nhận các lô tài liệu lớn một cách êm ái mà không bị nghẽn (throttling).

Sự kiện này chuyển góc nhìn của tôi từ “làm cho API chạy được” sang chủ động thiết kế một kiến trúc serverless có khả năng mở rộng, tách rời và có ý thức về chi phí.

### Trải nghiệm sự kiện

#### Học hỏi từ những người làm thực tế

Được nghe trực tiếp từ các kỹ sư đã xây dựng hệ thống quy mô lớn, thay vì giảng viên dạy từ slide, thật sự rất giá trị. Điều đó cho tôi bối cảnh về cách các dịch vụ AWS vận hành trong thực tế, không chỉ trong các bài hướng dẫn.

#### Hiểu kiến trúc qua benchmark

Các so sánh hiệu năng trực tiếp giữa Lambda và Docker trên EC2/ECS đặc biệt hữu ích. Thấy được con số thật khiến sự đánh đổi giữa các mô hình tính toán trở nên cụ thể hơn nhiều.

#### Động lực nghề nghiệp

Các phiên về thực tập và mã nguồn mở khiến tôi có động lực đầu tư bài bản hơn vào việc xây dựng một portfolio công khai. Đóng góp cho mã nguồn mở là điều tôi dự định theo đuổi tích cực hơn, song song với dự án FCAJ.

#### Bài học rút ra

Bài học cốt lõi từ sự kiện là việc xây dựng phần mềm cloud đáng tin cậy phụ thuộc vào sự kết hợp của hai điều: chọn đúng mô hình tính toán (Lambda) và đúng mô hình giao tiếp (SQS). Thành thạo kỹ thuật các công cụ này là quan trọng, nhưng tư duy học tập liên tục qua các dự án thực tế và sự tham gia cộng đồng cũng quan trọng không kém. Sự cân bằng này là điều tôi muốn mang theo khi tiếp tục phát triển trợ lý RAG pháp lý của mình.

#### Một số hình ảnh sự kiện

![Ảnh sự kiện 1](88c3aec0-f8ad-4cec-b477-58a85301425c.jpg)
![Ảnh sự kiện 2](d794b338-4c47-4f3d-99f7-32ed97d0792a.jpg)

> Nhìn chung, sự kiện không chỉ mang lại kiến thức kỹ thuật mà còn giúp tôi định hình lại cách nghĩ về thiết kế ứng dụng, hiện đại hóa hệ thống và hợp tác giữa các nhóm.
