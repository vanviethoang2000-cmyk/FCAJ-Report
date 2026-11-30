---
title: "Sự kiện 3"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch: “First Cloud AI Journey”

### Thông tin sự kiện

- **Thời gian:** Thứ Bảy, ngày 24/10/2026, từ 9:00 đến 12:00
- **Địa điểm:** Tầng 26, Bitexco Financial Tower, Thành phố Hồ Chí Minh, Việt Nam
- **Vai trò:** Người tham dự

### Diễn giả

- **Thinh Nguyen** – STYL Solutions
- **Nghị Danh Hoàng Hiếu** – Kỹ sư AI tại Renova Cloud
- **Kiều Nguyễn Đăng Khoa** – Trưởng nhóm Kỹ thuật, Chuyển đổi số tại ACB

### Mục tiêu sự kiện

Buổi meetup First Cloud AI Journey xoay quanh câu hỏi: các nhóm kỹ thuật biến ý tưởng về cloud và AI thành hệ thống chạy được trong thực tế bằng cách nào? Năm phiên chia sẻ ngắn lần lượt nói về AI giọng nói tiếng Việt, ranh giới bảo mật cho AI agent và hạ tầng cloud, bộ nhớ của agent, và những thói quen vận hành cần có để dùng AI một cách có trách nhiệm. Nhìn chung, sự kiện cho thấy cách thiết kế trải nghiệm AI hữu ích mà vẫn giữ cho hệ thống phía sau an toàn và trong tầm kiểm soát.

### Nội dung nổi bật

- **Demo trực tiếp hệ thống phỏng vấn bằng AI giọng nói tiếng Việt:** Thinh Nguyen giới thiệu hệ thống phỏng vấn bằng AI và cho chạy thử trong một cuộc gọi thật. AI tiến hành vòng phỏng vấn sàng lọc đầu tiên bằng tiếng Việt cho vị trí kỹ sư cloud, qua đó cho thấy nhận dạng giọng nói, hiểu nội dung và trả lời bằng giọng nói phối hợp với nhau ra sao trong một cuộc tương tác với người dùng.
- **Quyền truy cập giữa các tài khoản trong AWS Organizations:** Một phiên về bảo mật bàn về việc quản lý truy cập giữa nhiều tài khoản AWS và nhấn mạnh sự cần thiết của việc xác định rõ quyền hạn và ranh giới quanh tài nguyên cloud.
- **Đưa kiểm tra bảo mật vào quy trình phát triển:** Một phiên khác nói về việc quét Infrastructure-as-Code ngay trong pull request và tấn công thử môi trường staging dưới vai một người dùng có ý đồ xấu để tìm ra điểm yếu trước khi phát hành.
- **Bộ nhớ cho agent khi chạy thật:** Phiên AgentCore giải thích bộ nhớ ngắn hạn và dài hạn, đồng thời nêu ra các câu hỏi thiết kế khi cho phép agent sử dụng ngữ cảnh qua thời gian.
- **Hàng rào an toàn khi vận hành agent:** Phần thảo luận cuối bàn về việc theo dõi lượng token tiêu thụ ở từng thành phần, dọn bỏ ngữ cảnh đã cũ và chặn agent thực hiện các thao tác mang tính phá hủy.

### Những điều học được

- **Độ trễ quyết định trải nghiệm:** Trợ lý giọng nói phải nghe, hiểu, trả lời và nói tự nhiên ngay giữa cuộc hội thoại. Trả lời đúng là chưa đủ nếu độ trễ khiến cuộc trò chuyện bị ngắt quãng.
- **Tự chủ phải đi kèm giới hạn rõ ràng:** Trước khi nối công cụ AI vào hệ thống thật, nhóm cần quyết định nó được truy cập những gì và được phép làm những hành động nào.
- **Bảo mật là một phần của vòng đời phát triển:** Rà soát Infrastructure-as-Code khi tạo pull request và kiểm thử đối kháng trên staging giúp phát hiện rủi ro sớm hơn.
- **Bộ nhớ của agent phải được quản lý chủ động:** Bộ nhớ ngắn hạn và dài hạn giúp agent hữu ích hơn, nhưng ngữ cảnh được lưu phải liên quan, còn cập nhật và được xử lý cẩn thận.
- **Kiểm soát vận hành là điều bắt buộc:** Theo dõi lượng token, loại bỏ ngữ cảnh lỗi thời và chặn hành động phá hủy giúp hệ thống AI ổn định, dễ dự đoán và dễ quản lý hơn.

### Ứng dụng vào công việc

- **Nhìn vào toàn bộ tương tác:** Khi đánh giá tính năng AI cho SecureLearn, cần xét cả thời gian phản hồi và trải nghiệm chung của người dùng chứ không chỉ độ chính xác của mô hình.
- **Xác định quyền hạn trước khi tích hợp AI:** Ghi rõ thành phần AI được đọc hay sửa những gì, và tuân theo nguyên tắc đặc quyền tối thiểu khi kết nối với tài nguyên cloud.
- **Đưa kiểm tra bảo mật lên sớm hơn:** Tìm hiểu việc thêm bước rà soát Infrastructure-as-Code và kiểm thử đối kháng vào quy trình phát triển và staging.
- **Quản lý ngữ cảnh như một loại tài nguyên:** Nếu dùng bộ nhớ cho agent, cần quyết định lưu thông tin gì, khi nào hết hạn và làm sao để dữ liệu cũ hoặc nhạy cảm không chi phối các câu trả lời về sau.
- **Theo dõi mức sử dụng và hành động:** Giám sát chi phí liên quan đến AI và đặt cơ chế bảo vệ để mọi thao tác có ảnh hưởng lớn hay mang tính phá hủy đều phải được kiểm tra trước.

### Trải nghiệm tại sự kiện

**“First Cloud AI Journey”** giúp tôi nối liền những gì AI làm được với khối lượng công việc kỹ thuật cần có để AI thật sự hữu ích. Ấn tượng nhất với tôi là phần demo AI giọng nói tiếng Việt: Thinh Nguyen và nhóm của anh cho hệ thống thực hiện vòng phỏng vấn đầu tiên qua điện thoại, nhờ vậy AI hội thoại không còn là khái niệm mà trở thành thứ tôi được tận mắt xem, tận tai nghe.

Các phần về bảo mật và AgentCore bổ sung cho bản demo bằng cách chỉ ra những gì cần bao quanh một tính năng AI khi đưa vào hệ thống thật. Chúng khiến tôi không chỉ nghĩ agent có thể làm gì, mà còn tự hỏi agent nên được phép làm gì, cần giữ lại ngữ cảnh nào và việc sử dụng cần được theo dõi ra sao. Gộp lại, các phiên cho thấy phát triển AI là sự kết hợp của trải nghiệm người dùng, hạ tầng, bảo mật và vận hành liên tục.

### Bài học rút ra

- Với AI giọng nói, phản hồi nhanh và hội thoại trôi chảy ảnh hưởng lớn đến cảm nhận về chất lượng hệ thống.
- AI agent cần hoạt động trong giới hạn truy cập và hành động được xác định rõ.
- Kiểm tra bảo mật phát huy tác dụng tốt nhất khi nằm trong quy trình phát triển và staging.
- Bộ nhớ agent, lượng token sử dụng và các hành động có thể gây phá hủy đều cần cơ chế kiểm soát vận hành có chủ đích.
- Đi từ bản demo AI đến một hệ thống đáng tin cậy đòi hỏi quan tâm đến toàn bộ trải nghiệm và hạ tầng phía sau.

### Hình ảnh sự kiện
![Ảnh sự kiện](../../../images/events/IMG_6240.jpeg)
