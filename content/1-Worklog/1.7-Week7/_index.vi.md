---
title: "Nhật ký công việc - Tuần 7"
date: 2026-10-26
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Học các thành phần phi máy chủ mà nhánh AI và cảnh báo của SecureLearn sẽ dùng.
* Viết Lambda function bằng Python và thực hành các cách kích hoạt khác nhau.
* Bảo vệ API bằng Amazon Cognito và API Gateway, dùng SNS và SQS cho cảnh báo và xử lý bất đồng bộ.

### Thời gian

**26/10/2026 – 01/11/2026** · Nhóm **Rito3077** · Dự án **SecureLearn**

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | Phát triển hàm Lambda Python đọc, ghi object trong S3 và item trong DynamoDB, được kích hoạt bởi sự kiện S3 và dùng execution role đặc quyền tối thiểu. | 26/10/2026 | 26/10/2026 | [Serverless - Lambda tương tác với S3 và DynamoDB](https://000078.awsfcaj.com/) và [Sử dụng AWS Lambda với Amazon S3](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html) |
| Thứ Ba | Bật stream cho một bảng thử nghiệm để mỗi item mới gọi Lambda, sau đó thêm lịch EventBridge Scheduler chạy cùng function đó mỗi 5 phút làm dự phòng. | 27/10/2026 | 27/10/2026 | [Sử dụng AWS Lambda với DynamoDB](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html) và [EventBridge Scheduler](https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html) |
| Thứ Tư | Tạo Cognito user pool cho đăng ký, đăng nhập, cấp JWT và bảo vệ endpoint API Gateway bằng Cognito authorizer và xác thực yêu cầu. | 28/10/2026 | 28/10/2026 | [Serverless - Xác thực với Amazon Cognito](https://000081.awsfcaj.com/) và [Xác thực yêu cầu API](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-method-request-validation.html) |
| Thứ Năm | Cấu hình SNS topic với đăng ký email để gửi cảnh báo cho quản trị viên và hàng đợi SQS để tách rời xử lý bất đồng bộ. | 29/10/2026 | 29/10/2026 | [Serverless - Xử lý đơn hàng với SQS và SNS](https://000083.awsfcaj.com/) và [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) |
| Thứ Sáu | Tích hợp trigger sự kiện, API endpoint có xác thực, hàng đợi và topic thành pipeline phi máy chủ, sau đó giám sát bằng CloudWatch Logs, metric và X-Ray trace. | 30/10/2026 | 30/10/2026 | [Serverless - Giám sát với CloudWatch và X-Ray](https://000085.awsfcaj.com/) |

### Kết quả đạt được tuần 7:

* Viết Lambda Python và kích hoạt chúng từ sự kiện tải tệp lên S3, thay đổi trong bảng và lịch hẹn giờ.
* Bảo vệ REST endpoint bằng Cognito user pool, JWT authorizer và xác thực yêu cầu của API Gateway.
* Dùng SNS để gửi thông báo cho quản trị viên và SQS để tách rời các dịch vụ bất đồng bộ.
* Giám sát toàn bộ pipeline phi máy chủ bằng CloudWatch và X-Ray.
