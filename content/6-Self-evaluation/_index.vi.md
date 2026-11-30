---
title: "Tự đánh giá"
date: 2026-11-30
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong 12 tuần đầu thực tập tại **Công ty TNHH Amazon Web Services Viet Nam**, thuộc chương trình **Workforce Bootcamp - First Cloud AI Journey**, tôi đã đi từ những kiến thức AWS nền tảng đến việc cùng nhóm xây dựng một hệ thống hoàn chỉnh trên cloud.

Bốn tuần đầu, tôi tập trung vào các dịch vụ cốt lõi như IAM, VPC, EC2, S3, RDS, Load Balancer, CloudFront, WAF, Docker, ECR và ECS Fargate. Từ tuần 5, tôi tham gia dự án **SecureLearn**, một hệ thống bảo vệ nội dung video cho các trung tâm đào tạo vừa và nhỏ. Trong dự án, tôi tham gia các phần:

- Tải video lên S3 bằng presigned URL, chuyển đổi và mã hóa HLS AES-128.
- Cấp playback token, xác thực người dùng với Cognito.
- Triển khai backend trên ECS Fargate, phân phối frontend qua CloudFront kết hợp WAF.
- Xây dựng nhánh AI phát hiện truy cập bất thường bằng Isolation Forest trên Lambda và gửi cảnh báo qua SNS.

Bên cạnh dự án, tôi đã viết bản đề xuất giải pháp theo AWS Well-Architected, ba bài blog kỹ thuật (Zero Trust & Least Privilege, AWS Organizations & SCP, so sánh Amazon Linux AMI với Windows AMI), tài liệu workshop hướng dẫn triển khai SecureLearn, và tham dự bốn sự kiện của cộng đồng Cloud & AI.

Qua quá trình này, tôi học được cách tiếp thu nhanh công nghệ mới, gỡ lỗi trên một hệ thống có nhiều thành phần liên kết với nhau và trình bày lại các nội dung kỹ thuật một cách dễ hiểu. Tôi cũng nhận ra mình cần chủ động hơn và quản lý thời gian tốt hơn, nhất là ở những giai đoạn có nhiều đầu việc cùng lúc.

Dưới đây là phần tự đánh giá của tôi theo từng tiêu chí:

| STT | Tiêu chí | Tốt | Khá | Trung bình | Nhận xét |
|---|---|:---:|:---:|:---:|---|
| 1 | Kiến thức |  | ✓ |  | Nắm được các dịch vụ AWS cốt lõi và vận dụng vào SecureLearn; một số mảng như tối ưu chi phí và vận hành ở quy mô lớn vẫn cần học sâu hơn |
| 2 | Khả năng học hỏi | ✓ |  |  | Tiếp thu nhanh các dịch vụ mới như Cognito, DynamoDB Streams, EventBridge và áp dụng được ngay vào dự án |
| 3 | Tính chủ động |  | ✓ |  | Có tự tìm hiểu thêm ngoài nhiệm vụ được giao, nhưng đôi khi còn chờ hướng dẫn trước khi bắt tay vào việc mới |
| 4 | Tính kỷ luật | ✓ |  |  | Tham gia đầy đủ, ghi worklog đều đặn hằng tuần và hoàn thành các nhiệm vụ được giao |
| 5 | Giao tiếp | ✓ |  |  | Trình bày ý tưởng và tiến độ rõ ràng trong các buổi trao đổi với nhóm |
| 6 | Làm việc nhóm | ✓ |  |  | Phối hợp tốt với các thành viên khi chia việc, tích hợp các thành phần và sửa lỗi chung |
| 7 | Giải quyết vấn đề | ✓ |  |  | Xử lý có phương pháp các lỗi về pipeline video, vòng đời token và cấu hình CloudFront/WAF |
| 8 | Đóng góp cho dự án | ✓ |  |  | Hoàn thành các phần chính của SecureLearn, bản đề xuất và tài liệu workshop |
| 9 | Quản lý thời gian |  | ✓ |  | Một số đầu việc phải lùi hạn do ước lượng chưa sát khối lượng công việc |
| 10 | Tài liệu | ✓ |  |  | Tài liệu đề xuất, blog và workshop được viết rõ ràng, có hướng dẫn từng bước |

### Những khía cạnh cần cải thiện

* **Đóng góp ý tưởng cho nhóm:** Mạnh dạn đưa ra đề xuất cải tiến kiến trúc và quy trình làm việc trong các buổi họp nhóm, thay vì chỉ tập trung hoàn thành phần việc của mình.
* **Báo cáo tiến độ minh bạch:** Cập nhật tình trạng công việc cho nhóm thường xuyên hơn và báo sớm khi một đầu việc có nguy cơ trễ, để cả nhóm kịp điều chỉnh kế hoạch.
* **Kiểm thử và giám sát từ sớm:** Viết kiểm thử tự động và thiết lập CloudWatch alarm ngay từ khi phát triển, thay vì chỉ kiểm thử thủ công ở giai đoạn cuối dự án.
* **Tiếng Anh chuyên ngành:** Rèn luyện khả năng đọc tài liệu AWS và trình bày nội dung kỹ thuật bằng tiếng Anh một cách tự tin, lưu loát hơn.
