---
title: "Nhật ký công việc - Tuần 2"
date: 2026-09-21
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Xây dựng nền tảng mạng và điện toán với Amazon VPC và Amazon EC2.
* Cấp quyền cho ứng dụng truy cập dịch vụ AWS qua IAM role thay vì access key.
* Thực hành các dịch vụ lưu trữ và cơ sở dữ liệu cốt lõi: lưu trữ website tĩnh trên Amazon S3 và Amazon RDS.

### Thời gian

**21/09/2026 – 27/09/2026**

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | Tạo VPC với subnet public và private trên hai Availability Zone, Internet Gateway, route table và security group. | 21/09/2026 | 21/09/2026 | [Triển khai hạ tầng mạng với Amazon VPC](https://000003.awsfcaj.com) |
| Thứ Ba | Tìm hiểu AMI, loại instance, key pair và security group; khởi chạy, kết nối EC2 instance và triển khai ứng dụng mẫu. | 22/09/2026 | 22/09/2026 | [Bắt đầu và triển khai ứng dụng trên Amazon EC2](https://000004.awsfcaj.com) |
| Thứ Tư | Tạo IAM role kèm instance profile để ứng dụng trên EC2 truy cập S3 mà không cần lưu access key. | 23/09/2026 | 23/09/2026 | [Cấp quyền ứng dụng qua IAM Role](https://000048.awsfcaj.com) |
| Thứ Năm | Lưu trữ website tĩnh trên S3, tìm hiểu Block Public Access, bucket policy, mã hóa và cách phục vụ frontend React từ S3. | 24/09/2026 | 24/09/2026 | [Lưu trữ website tĩnh với Amazon S3](https://000057.awsfcaj.com) |
| Thứ Sáu | Tạo cơ sở dữ liệu RDS trong private subnet với DB subnet group và security group, kết nối từ EC2 và tìm hiểu backup tự động, snapshot. | 25/09/2026 | 25/09/2026 | [Tạo cơ sở dữ liệu trên Amazon RDS](https://000005.awsfcaj.com) |

### Kết quả đạt được tuần 2:

* Xây dựng VPC cơ bản và hiểu cách subnet, route table, security group kiểm soát lưu lượng.
* Khởi chạy EC2 instance và dùng IAM role để cấp quyền truy cập dịch vụ AWS an toàn.
* Lưu trữ nội dung tĩnh trên S3 và kết nối ứng dụng với cơ sở dữ liệu RDS riêng tư.
