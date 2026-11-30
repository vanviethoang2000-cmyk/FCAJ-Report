---
title: "Nhật ký công việc - Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Tăng tính sẵn sàng cho ứng dụng với Application Load Balancer và EC2 Auto Scaling.
* Giám sát và kiểm toán tài nguyên AWS với Amazon CloudWatch và AWS CloudTrail.
* Tìm hiểu tầng edge: DNS với Route 53, phân phối nội dung với CloudFront, chứng chỉ TLS với ACM và bảo vệ bằng AWS WAF.

### Thời gian

**28/09/2026 – 04/10/2026**

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | Tạo launch template, Auto Scaling group trên hai Availability Zone và Application Load Balancer với target group, health check; cấu hình chính sách target tracking. | 28/09/2026 | 28/09/2026 | [Tự động mở rộng ứng dụng với Amazon EC2 Auto Scaling](https://000006.awsfcaj.com) |
| Thứ Ba | Xem metric, thu thập log, tạo dashboard và alarm kèm thông báo trong CloudWatch; bật CloudTrail trail để ghi lại hoạt động API. | 29/09/2026 | 29/09/2026 | [Giám sát hệ thống với Amazon CloudWatch](https://000008.awsfcaj.com) và [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) |
| Thứ Tư | Tìm hiểu hosted zone, loại bản ghi và chính sách định tuyến của Route 53; thực hành phân giải DNS lai giữa mạng local và VPC. | 30/09/2026 | 30/09/2026 | [DNS lai với Amazon Route 53](https://000010.awsfcaj.com) và [Chính sách định tuyến Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html) |
| Thứ Năm | Cấu hình CloudFront distribution phía trước S3 origin với Origin Access Control, cache behavior và chứng chỉ ACM cho HTTPS; tìm hiểu signed URL cho nội dung riêng tư. | 01/10/2026 | 01/10/2026 | [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html), [signed URL](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PrivateContent.html) và [AWS Certificate Manager](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html) |
| Thứ Sáu | Tạo AWS WAF web ACL với managed rule và rate-based rule, gắn vào CloudFront distribution và kiểm tra các yêu cầu bị chặn. | 02/10/2026 | 02/10/2026 | [Bảo vệ ứng dụng và API với AWS WAF](https://000026.awsfcaj.com) |

### Kết quả đạt được tuần 3:

* Triển khai tầng web có cân bằng tải và tự động mở rộng, kiểm tra health check và hành vi mở rộng.
* Thiết lập dashboard, alarm CloudWatch và kiểm toán bằng CloudTrail để theo dõi tài nguyên và lời gọi API.
* Xây dựng tầng edge với Route 53, CloudFront, ACM và WAF, hiểu cách signed URL bảo vệ nội dung riêng tư.
