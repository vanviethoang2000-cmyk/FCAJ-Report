---
title: "Nhật ký công việc - Tuần 6"
date: 2026-10-19
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Chuẩn bị kho S3 riêng tư cho video gốc, đầu ra HLS và mô hình AI của SecureLearn.
* Bảo vệ khóa và thông tin bí mật bằng AWS KMS và AWS Secrets Manager.
* So sánh RDS và DynamoDB cho dữ liệu của SecureLearn, so sánh các cách tạo video HLS được mã hóa (FFmpeg và Elemental MediaConvert).

### Thời gian

**19/10/2026 – 25/10/2026** · Nhóm **Rito3077** · Dự án **SecureLearn**

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | Dựng bucket riêng tư chia thư mục `videos/`, `hls/`, `models/`, bật versioning, thêm rule xóa video gốc sau một thời gian và tạo link presigned ngắn hạn để tải lên, tải xuống. | 19/10/2026 | 19/10/2026 | [S3 pre-signed URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html), [Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) và [S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |
| Thứ Ba | Tạo customer managed key trong KMS với key policy, bật SSE-KMS cho S3, lưu thông tin đăng nhập cơ sở dữ liệu trong Secrets Manager được mã hóa bằng khóa này và xem lịch sử sử dụng khóa trong CloudTrail. | 20/10/2026 | 20/10/2026 | [Quản lý khóa với AWS KMS](https://000033.awsfcaj.com) và [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) |
| Thứ Tư | Dựng cơ sở dữ liệu PostgreSQL cho người dùng và bài học trong private subnet, thử failover Multi-AZ và khôi phục dữ liệu từ snapshot tự động. | 21/10/2026 | 21/10/2026 | [Triển khai Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html), [backup tự động](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html) và [promote read replica](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.Promote.html) |
| Thứ Năm | Thiết kế bảng DynamoDB với partition key và sort key, so sánh capacity on-demand và provisioned (RCU/WCU), tìm hiểu GSI và đo kiểm thao tác CRUD so với RDS bằng script boto3. | 22/10/2026 | 22/10/2026 | [Kiến trúc nâng cao với Amazon DynamoDB](https://000039.awsfcaj.com), [chế độ capacity](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/capacity-mode.html) và [Boto3 DynamoDB](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/dynamodb.html) |
| Thứ Sáu | Thử job Elemental MediaConvert tạo HLS mã hóa AES-128 từ tệp MP4 trên S3, so sánh với việc chạy FFmpeg trong container backend về chi phí và khả năng kiểm soát, chọn FFmpeg cho SecureLearn. | 23/10/2026 | 23/10/2026 | [AWS Elemental MediaConvert](https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html) và [FFmpeg HLS muxer](https://ffmpeg.org/ffmpeg-formats.html#hls-2) |

### Kết quả đạt được tuần 6:

* Tổ chức kho S3 riêng tư theo loại nội dung, có versioning, rule hết hạn và truy cập qua presigned URL.
* Quản lý khóa mã hóa bằng KMS và lưu thông tin đăng nhập an toàn trong Secrets Manager.
* Quyết định lưu dữ liệu quan hệ trong PostgreSQL và log xem video số lượng lớn trong DynamoDB.
* So sánh MediaConvert và FFmpeg để tạo HLS mã hóa, chọn FFmpeg trên ECS cho luồng phát video bảo vệ của SecureLearn.
