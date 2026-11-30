---
title: "Nhật ký công việc - Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Đóng gói ứng dụng bằng Docker và lưu image trên Amazon ECR.
* Chạy container trên Amazon ECS với AWS Fargate phía sau Application Load Balancer.
* Tự động build và triển khai từ GitHub với AWS CodePipeline, thực hành kiến trúc riêng tư có tính sẵn sàng cao.

### Thời gian

**05/10/2026 – 11/10/2026**

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | Viết Dockerfile, build và chạy container image trên máy local, dùng Docker Compose cho ứng dụng nhiều container và đẩy image lên Amazon ECR. | 05/10/2026 | 05/10/2026 | [Triển khai ứng dụng với Docker](https://000015.awsfcaj.com) và [Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html) |
| Thứ Ba | Tạo ECS cluster, task definition và service, công khai container qua Application Load Balancer. | 06/10/2026 | 06/10/2026 | [Triển khai ứng dụng lên Amazon ECS](https://000016.awsfcaj.com) |
| Thứ Tư | Chạy ECS service trên AWS Fargate trong private subnet, cấu hình task role, mạng awsvpc, CloudWatch Logs và service auto scaling. | 07/10/2026 | 07/10/2026 | [AWS Fargate cho Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html) |
| Thứ Năm | Xây dựng pipeline CI/CD lấy mã nguồn từ GitHub, build image bằng CodeBuild, đẩy lên ECR và tự động triển khai lên ECS. | 08/10/2026 | 08/10/2026 | [Triển khai ứng dụng với AWS CodePipeline](https://000017.awsfcaj.com) |
| Thứ Sáu | Triển khai ứng dụng web có tính sẵn sàng cao với EC2 và RDS Multi-AZ trong private subnet, VPC endpoint, truy cập qua Session Manager và mật khẩu cơ sở dữ liệu lưu trong Secrets Manager. | 09/10/2026 | 09/10/2026 | [Triển khai WordPress trên AWS Cloud](https://000021.awsfcaj.com) và [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) |

### Kết quả đạt được tuần 4:

* Đóng gói ứng dụng thành Docker image và quản lý trên Amazon ECR.
* Chạy dịch vụ container trên ECS Fargate phía sau ALB mà không cần quản lý máy chủ.
* Tự động hóa build và triển khai container từ GitHub với CodePipeline.
* Thực hành kiến trúc riêng tư có tính sẵn sàng cao với VPC endpoint, Session Manager và Secrets Manager.
