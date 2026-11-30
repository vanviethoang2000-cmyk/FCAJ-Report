---
title: "Nhật ký công việc - Tuần 8"
date: 2026-11-02
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Hoàn thiện kiến trúc AWS bốn tầng của SecureLearn: xử lý media, phân phối và kiểm soát truy cập, bảo mật, AI và truy vết.
* Xây dựng luồng tải lên và xử lý video: tải trực tiếp lên S3 bằng presigned URL và mã hóa HLS bằng FFmpeg trên backend Spring Boot.
* Triển khai phát video có bảo vệ với đăng nhập Cognito, playback token và trình phát HLS trên React.

### Thời gian

**02/11/2026 – 08/11/2026** · Nhóm **Rito3077** · Dự án **SecureLearn**

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | Vẽ sơ đồ kiến trúc SecureLearn và mô tả luồng tải lên, phát video và AI qua CloudFront, WAF, S3, ALB, ECS Fargate, RDS, Cognito, DynamoDB, Lambda, EventBridge, SNS, KMS và Secrets Manager. | 02/11/2026 | 02/11/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) và sơ đồ kiến trúc SecureLearn |
| Thứ Ba | Xây dựng API tải lên cấp presigned URL 15 phút để giảng viên tải video gốc trực tiếp vào thư mục riêng tư `videos/` trên S3, mã hóa bằng SSE-KMS. | 03/11/2026 | 03/11/2026 | [Tải object lên bằng presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) |
| Thứ Tư | Bổ sung xử lý FFmpeg vào backend Spring Boot để chuyển video thành HLS mã hóa AES-128 (`master.m3u8`, các segment và `content.key`) trong thư mục `hls/`, sau đó cập nhật bài học trong RDS. | 04/11/2026 | 04/11/2026 | [FFmpeg HLS muxer](https://ffmpeg.org/ffmpeg-formats.html#hls-2) và ghi chú backend SecureLearn |
| Thứ Năm | Xây dựng API phát video: xác thực JWT của Cognito, cấp playback token HMAC-SHA256 hiệu lực 2 giờ, viết lại manifest, chỉ trả khóa cho người giữ token và chuyển hướng mỗi segment tới presigned URL 60 giây. | 05/11/2026 | 05/11/2026 | [Xác thực JWT của Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html) và thiết kế API SecureLearn |
| Thứ Sáu | Tích hợp đăng ký, xác minh OTP, đăng nhập và nhóm người dùng của Cognito vào ứng dụng React, xây dựng trình phát cơ bản bằng hls.js để phát luồng video được bảo vệ. | 06/11/2026 | 06/11/2026 | [Amazon Cognito user pool](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html) và [hls.js](https://github.com/video-dev/hls.js) |

### Kết quả đạt được tuần 8:

* Hoàn thành tài liệu kiến trúc và luồng dữ liệu của SecureLearn cho cả bốn tầng.
* Hoàn thành luồng tải lên và xử lý FFmpeg, lưu HLS mã hóa AES-128 trong S3 riêng tư.
* Triển khai phát video dựa trên token để khóa và segment chỉ được cấp cho học viên đã đăng nhập và có token hợp lệ.
* Kết nối xác thực Cognito và trình phát hls.js hoạt động trên frontend React.
