---
title: "Nhật ký công việc - Tuần 12"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Sửa các lỗi còn lại và hoàn thiện giao diện SecureLearn trước buổi demo cuối.
* Hoàn thành các sản phẩm cuối: video demo, blog kỹ thuật và hướng dẫn workshop.
* Nhìn lại 12 tuần đã qua và tổng kết những gì đã học trước khi nộp báo cáo.

### Thời gian

**30/11/2026** · Ngày nộp báo cáo · Nhóm **Rito3077** · Dự án **SecureLearn**

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | Sửa các lỗi cuối cùng từ đợt kiểm thử bảo mật, chỉnh giao diện trình phát và trang quản trị, xác nhận toàn bộ luồng tải lên, phát video và cảnh báo trên hệ thống đã triển khai. | 30/11/2026 | 30/11/2026 | [Tuần 10: kiểm thử](../1.10-week10/) và [Tuần 11: rà soát bảo mật](../1.11-week11/) |
| Thứ Hai | Quay video demo 5–7 phút, đăng blog kỹ thuật, hoàn thiện hướng dẫn workshop và liệt kê các tài nguyên cần dọn dẹp sau chương trình. | 30/11/2026 | 30/11/2026 | [Workshop](../../5-workshop/) và [Tuần 8: kiến trúc](../1.8-week8/) |
| Thứ Hai | Đọc lại toàn bộ nhật ký các tuần và viết bản tổng kết bài học về kỹ thuật và làm việc nhóm trong chương trình. | 30/11/2026 | 30/11/2026 | [Tuần 1: nền tảng AWS](../1.1-week1/), [Tuần 4: container](../1.4-week4/) và [Tuần 7: phi máy chủ](../1.7-week7/) |

### Tổng kết các kiến thức đã học:

* **Nền tảng và định danh:** Bảo mật tài khoản AWS, kiểm soát chi phí bằng Budgets, áp dụng IAM user, role và đặc quyền tối thiểu; dùng IAM role thay cho access key cho ứng dụng.
* **Mạng, phân phối và bảo mật edge:** Xây dựng VPC, ALB, Auto Scaling và phân phối nội dung qua Route 53, CloudFront, ACM và AWS WAF.
* **Container và CI/CD:** Đóng gói backend Spring Boot bằng Docker, lưu image trên ECR, chạy trên ECS Fargate và tự động triển khai từ GitHub.
* **Dữ liệu và bảo vệ:** Dùng S3 presigned URL, RDS PostgreSQL, DynamoDB, KMS và Secrets Manager để lưu trữ, bảo vệ video, khóa và thông tin đăng nhập; tạo HLS mã hóa AES-128 bằng FFmpeg.
* **Phi máy chủ và AI:** Kết hợp Lambda, DynamoDB Streams, EventBridge và SNS với mô hình Isolation Forest để phát hiện scraping và chia sẻ tài khoản, kèm watermark và truy vết rò rỉ.
* **Làm việc nhóm và bàn giao:** Lập kế hoạch sprint, review code qua pull request, kiểm thử bảo mật, ước tính chi phí và trình bày giải pháp qua đề xuất, demo, blog và workshop.

### Kết quả đạt được tuần 12:

* Hoàn thành bản demo SecureLearn ổn định gồm tải lên có bảo vệ, phát video, cảnh báo bất thường và truy vết rò rỉ.
* Hoàn thành video demo, blog kỹ thuật và hướng dẫn workshop là các sản phẩm cuối.
* Tổng kết các kỹ năng AWS và làm việc nhóm có được trong chương trình để áp dụng vào các dự án đám mây sau này.
