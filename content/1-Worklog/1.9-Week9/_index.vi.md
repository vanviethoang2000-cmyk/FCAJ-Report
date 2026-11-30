---
title: "Nhật ký công việc - Tuần 9"
date: 2026-11-09
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Triển khai backend SecureLearn lên ECS Fargate phía sau ALB kết nối RDS, đặt CloudFront và AWS WAF phía trước hệ thống.
* Ghi nhận hoạt động xem video vào DynamoDB và xác định các đặc trưng hành vi dùng cho phát hiện bất thường.
* Huấn luyện mô hình Isolation Forest và kết nối Lambda phát hiện bất thường với DynamoDB Streams, EventBridge và SNS.

### Thời gian

**09/11/2026 – 15/11/2026** · Nhóm **Rito3077** · Dự án **SecureLearn**

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | Đóng gói backend Spring Boot thành container, đẩy image lên ECR và triển khai trên ECS Fargate phía sau ALB kết nối RDS PostgreSQL; lấy mật khẩu cơ sở dữ liệu và khóa ký token từ Secrets Manager. | 09/11/2026 | 09/11/2026 | [Amazon ECS trên Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html) và [Secrets Manager với ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/specifying-sensitive-data-secrets.html) |
| Thứ Ba | Phục vụ bản build React từ S3 qua CloudFront, định tuyến `/api/*` tới ALB, gắn WAF web ACL với managed rule, giới hạn tần suất và danh sách IP cho API quản trị, đồng thời siết security group theo chuỗi CloudFront → ALB → ECS → RDS. | 10/11/2026 | 10/11/2026 | [CloudFront origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html) và [AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) |
| Thứ Tư | Ghi bản ghi `AccessLog` vào DynamoDB ở mỗi yêu cầu phát video và xác định các đặc trưng hành vi như số yêu cầu, khoảng thời gian tải, tỷ lệ tải tuần tự, tỷ lệ lỗi, số IP, thiết bị và video khác nhau. | 11/11/2026 | 11/11/2026 | [Thành phần cốt lõi của DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) và ghi chú telemetry SecureLearn |
| Thứ Năm | Huấn luyện mô hình Isolation Forest trên phiên xem bình thường và phiên giả lập scraping, chia sẻ tài khoản; đánh giá kết quả và lưu mô hình vào thư mục `models/` trên S3. | 12/11/2026 | 12/11/2026 | [scikit-learn IsolationForest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html) |
| Thứ Sáu | Xây dựng Lambda phát hiện bất thường với DynamoDB Streams trên `AccessLog` làm trigger chính và lịch EventBridge 5 phút làm dự phòng; lưu kết quả vào `AnomalyAlert` và gửi cảnh báo email qua SNS cho quản trị viên. | 13/11/2026 | 13/11/2026 | [Lambda với DynamoDB Streams](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html), [EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) và [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) |

### Kết quả đạt được tuần 9:

* Triển khai backend trên ECS Fargate với RDS và phục vụ toàn bộ hệ thống qua CloudFront được WAF bảo vệ.
* Ghi nhận hoạt động xem video trong DynamoDB và chuyển thành đặc trưng hành vi cho mô hình AI.
* Huấn luyện, lưu trữ mô hình Isolation Forest và kết nối chấm điểm gần thời gian thực có cơ chế dự phòng theo lịch.
* Tự động gửi cảnh báo SNS cho quản trị viên khi phát hiện hành vi đáng ngờ.
