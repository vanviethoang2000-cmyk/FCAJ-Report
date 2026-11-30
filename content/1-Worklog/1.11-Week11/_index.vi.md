---
title: "Nhật ký công việc - Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Tích hợp watermark và device fingerprint vào trình phát, xây dựng công cụ truy vết rò rỉ.
* Kiểm thử bảo mật nội bộ cho API, cơ chế kiểm soát truy cập và quản lý thông tin bí mật của SecureLearn.
* Rà soát chi phí và hoàn thiện đề xuất kỹ thuật theo AWS Well-Architected Framework.

### Thời gian

**23/11/2026 – 29/11/2026** · Nhóm **Rito3077** · Dự án **SecureLearn**

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | Tích hợp watermark động và device fingerprint vào trình phát hls.js, xây dựng công cụ truy vết so khớp watermark trong đoạn video bị rò rỉ với bản ghi `AccessLog` để xác định tài khoản nguồn. | 23/11/2026 | 23/11/2026 | Ghi chú truy vết rò rỉ SecureLearn |
| Thứ Ba | Kiểm thử bảo mật nội bộ: gọi API không có hoặc dùng JWT giả, dùng lại playback token, yêu cầu khóa và segment trực tiếp từ S3, kiểm tra giới hạn tần suất của WAF. | 24/11/2026 | 24/11/2026 | [OWASP API Security Top 10](https://owasp.org/API-Security/) và bộ test case SecureLearn |
| Thứ Tư | Rà soát IAM role, security group, key policy của KMS và quyền truy cập Secrets Manager để đảm bảo đặc quyền tối thiểu, đồng thời sửa các lỗi phát hiện khi kiểm thử. | 25/11/2026 | 25/11/2026 | [Thực hành bảo mật IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| Thứ Năm | Ước tính chi phí hằng tháng bằng AWS Pricing Calculator, loại bỏ NAT Gateway, lên kế hoạch tắt ECS và RDS ngoài giờ làm việc và đặt cảnh báo AWS Budgets cho tài khoản nhóm. | 26/11/2026 | 26/11/2026 | [AWS Pricing Calculator](https://calculator.aws/) và [AWS Budgets](https://000007.awsfcaj.com) |
| Thứ Sáu | Đối chiếu thiết kế với sáu trụ cột Well-Architected và hoàn thiện đề xuất kỹ thuật gồm kiến trúc, luồng dữ liệu, rủi ro và ước tính chi phí. | 27/11/2026 | 27/11/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) và đề xuất kỹ thuật SecureLearn |

### Kết quả đạt được tuần 11:

* Tích hợp watermark và fingerprint vào luồng phát video, hoàn thành công cụ truy vết rò rỉ.
* Xác minh qua kiểm thử nội bộ rằng khóa, segment và API không thể truy cập khi thiếu thông tin xác thực hợp lệ.
* Siết chặt IAM, security group và key policy theo nguyên tắc đặc quyền tối thiểu.
* Hoàn thiện đề xuất kỹ thuật tối ưu chi phí, đã đối chiếu với Well-Architected Framework.
