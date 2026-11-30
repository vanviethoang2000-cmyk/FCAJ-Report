---
title: "Nhật ký công việc - Tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Ổn định pipeline phát hiện bất thường bằng cách sửa lỗi xử lý dữ liệu và tinh chỉnh ngưỡng của mô hình.
* Phát triển watermark động và device fingerprint để hỗ trợ truy vết rò rỉ.
* Tăng khả năng quan sát với CloudWatch, CloudTrail và kiểm thử toàn bộ vòng đời playback token.

### Thời gian

**16/11/2026 – 22/11/2026** · Nhóm **Rito3077** · Dự án **SecureLearn**

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | Gỡ lỗi pipeline Lambda: chuyển số thực sang `Decimal` khi ghi DynamoDB, sắp xếp log truy cập theo timestamp trước khi tạo cửa sổ đặc trưng và xử lý các batch rỗng hoặc thiếu dữ liệu từ stream. | 16/11/2026 | 16/11/2026 | [Kiểu dữ liệu DynamoDB trong Boto3](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/customizations/dynamodb.html) và ghi chú gỡ lỗi SecureLearn |
| Thứ Ba | Tinh chỉnh ngưỡng contamination của Isolation Forest bằng các phiên phát lại, giảm cảnh báo sai và bắt đầu lưu các trường hợp bị gắn cờ để huấn luyện lại sau này. | 17/11/2026 | 17/11/2026 | [Phát hiện ngoại lai trong scikit-learn](https://scikit-learn.org/stable/modules/outlier_detection.html) |
| Thứ Tư | Xây dựng watermark động bằng JavaScript hiển thị user ID và IP của học viên trên video, thay đổi vị trí theo thời gian để khó bị cắt bỏ. | 18/11/2026 | 18/11/2026 | Ghi chú frontend SecureLearn |
| Thứ Năm | Thêm device fingerprint vào yêu cầu phát video, tạo log group, metric filter và alarm CloudWatch cho backend và Lambda, rà soát sự kiện CloudTrail của các lời gọi API nhạy cảm. | 19/11/2026 | 19/11/2026 | [CloudWatch metric filter](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringLogData.html) và [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) |
| Thứ Sáu | Kiểm thử vòng đời token từ đầu đến cuối: phát video hợp lệ, token hết hạn, dùng lại token trên thiết bị khác, URL segment hết hạn và các cảnh báo bất thường tương ứng. | 20/11/2026 | 20/11/2026 | Bộ test case SecureLearn |

### Kết quả đạt được tuần 10:

* Lambda phát hiện bất thường hoạt động ổn định với kiểu dữ liệu, thứ tự và xử lý batch chính xác.
* Giảm cảnh báo sai nhờ tinh chỉnh ngưỡng mô hình và lưu lại các trường hợp bị gắn cờ.
* Hoàn thành watermark động di chuyển và device fingerprint phục vụ truy vết rò rỉ.
* Xác minh các tình huống token hết hạn và bị lạm dụng từ đầu đến cuối, có giám sát CloudWatch.
