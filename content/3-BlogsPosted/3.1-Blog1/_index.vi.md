---
title: "Bài blog 1"
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Bảo mật AWS: Không tin cậy mặc định & Đặc quyền tối thiểu
Trong nhiều hệ thống mạng truyền thống, bảo mật thường được thiết lập dựa trên ranh giới mạng. Điều này có nghĩa là nếu bạn ở bên trong mạng nội bộ, bạn sẽ được tin cậy theo mặc định. Dù cách tiếp cận này khá đơn giản, nó không còn đủ an toàn trong môi trường đám mây hiện đại. Nếu kẻ tấn công vượt qua được vành đai bên ngoài, toàn bộ hệ thống có thể bị xâm nhập hoàn toàn do thiếu các lớp bảo vệ chặt chẽ bên trong.
Trong quá trình tìm hiểu AWS, mình đã đọc được một số tài liệu thú vị về việc triển khai kiến trúc Zero Trust (Không tin cậy mặc định) và nguyên lý Least Privilege (Đặc quyền tối thiểu). Các bài viết này (bao gồm một bài từ AWS Builder Center xuất bản vào tháng 9 năm 2026) đi sâu vào cách chuyển dịch từ tin cậy dựa trên mạng sang tin cậy dựa trên danh tính. Điều khiến mình thấy đặc biệt cuốn hút là việc giải quyết bài toán này không dựa vào một dịch vụ đơn lẻ nào; thay vào đó, nó kết hợp nhiều dịch vụ AWS thành một hệ thống phòng thủ đa lớp hoàn chỉnh.
### BÀI TOÁN CẦN GIẢI QUYẾT
Hãy tưởng tượng một hệ thống đám mây nơi các dịch vụ và người dùng liên tục tương tác với nhau:
- Người dùng truy cập các ứng dụng nội bộ.
- Các microservice kết nối tới cơ sở dữ liệu.
- Ứng dụng bên thứ ba gọi các API nội bộ.
- Thiết bị quản trị kết nối tới máy chủ.
Nếu chỉ dựa vào vị trí mạng—chẳng hạn như giả định *"Mọi yêu cầu xuất phát từ Private Subnet đều an toàn theo mặc định"*—hệ thống có thể đối mặt với rủi ro rất lớn. Trong kịch bản này, cấp quyền dựa trên vị trí mạng không còn đáng tin cậy nữa.
Giải pháp được AWS đưa ra là xây dựng mô hình bảo mật Zero Trust—không bao giờ tin tưởng bất kỳ ai hay bất kỳ hệ thống nào theo mặc định, bất kể họ đang ở đâu.
### KIẾN TRÚC AWS VÀ CÁC NGUYÊN LÝ CỐT LÕI
Một trong những điểm mình rất thích ở mô hình Zero Trust trên AWS là cách hệ thống chia quy trình phòng thủ thành nhiều thành phần dựa trên các nguyên lý chặt chẽ:
- **Xác minh và Xác thực (Verify and Authenticate)**: AWS yêu cầu mọi người dùng và hệ thống phải liên tục chứng minh danh tính theo từng yêu cầu thay vì chỉ đăng nhập một lần. Hệ thống đánh giá các dữ liệu ngữ cảnh như danh tính người dùng, vị trí và tình trạng thiết bị để cấp quyền truy cập.
- **Truy cập Đặc quyền Tối thiểu (Least Privilege Access)**: Người dùng hoặc dịch vụ chỉ được cấp đúng mức quyền tối thiểu cần thiết để hoàn thành nhiệm vụ. AWS IAM Access Analyzer được dùng để phát hiện các quyền dư thừa và tinh chỉnh ranh giới quyền hạn chính xác.
- **Vi phân đoạn mạng (Micro-segmentation)**: Dữ liệu và hệ thống được chia nhỏ thành các phân đoạn cô lập nghiêm ngặt. AWS Transit Gateway và Security Groups được sử dụng để cô lập các khối lượng công việc nhạy cảm bên trong Amazon VPC.
- **Tự động hóa & Giám sát (Automation & Monitoring)**: Hệ thống được giám sát liên tục để phát hiện rủi ro và gửi cảnh báo. AWS GuardDuty và AWS Security Hub liên tục phân tích sự kiện để tự động phát hiện mối đe dọa hoặc các hành vi bất thường.
### ZERO TRUST HOẠT ĐỘNG NHƯ THẾ NÀO?
Không phải mọi yêu cầu truy cập đều dễ dàng được thông qua chỉ vì chúng bắt nguồn từ mạng nội bộ. Theo mô hình này, hệ thống áp dụng nguyên lý *"Giả định đã bị xâm nhập" (Assume Breach)*—luôn giả định rằng hệ thống có thể đã bị xâm phạm và thu hẹp mọi đường tấn công có thể.
Ví dụ, thay vì chỉ kiểm tra địa chỉ IP như mạng truyền thống: `10.0.0.123`
Hệ thống sẽ đánh giá toàn diện ngữ cảnh:
- **Danh tính (Identity)**: Role `App-Backend`
- **Hành động (Action)**: `s3:GetObject`
- **Tài nguyên (Resource)**: `arn:aws:s3:::customer-data`
- **Điều kiện (Condition)**: `MFA Active = True`, `Source VPC = vpc-12345`

Dựa trên thông tin danh tính theo ngữ cảnh này, hệ thống đưa ra quyết định truy cập, ngay cả khi địa chỉ IP thuộc vùng đáng tin cậy.
Đây là điểm khác biệt cốt lõi: sự bảo vệ được dẫn dắt bởi danh tính thay vì phụ thuộc duy nhất vào vành đai mạng đơn giản. Mã hóa dữ liệu và các kiểm soát mạng cũng được thực thi nghiêm ngặt nhằm giảm thiểu phạm vi ảnh hưởng (blast radius).
### NHỮNG ĐIỂM ĐÁNG CHÚ Ý
Nhận ra lớn nhất sau khi đọc các tài liệu này là góc nhìn rằng Zero Trust không phải là một sản phẩm đóng gói sẵn mà bạn có thể mua về dùng ngay. Quan trọng hơn, Zero Trust là một tư duy kiến trúc cần được thiết kế sâu vào hệ thống đám mây. AWS IAM đảm nhiệm quản lý danh tính cốt lõi, trong khi các dịch vụ khác chịu trách nhiệm phân đoạn mạng, kiểm soát lưu lượng, giám sát và phản ứng sự cố tự động. Bạn có thể hình dung một luồng cơ bản như sau: `Xác thực qua IAM → Kiểm soát lưu lượng mạng qua Security Groups/VPC → Giám sát sự kiện qua CloudTrail → Phân tích & Phát hiện mối đe dọa qua GuardDuty`. Mỗi dịch vụ giải quyết một bài toán riêng, nhưng khi kết hợp lại, chúng tạo thành cơ chế phòng thủ chiều sâu vững chắc khó bị bẻ gãy. Qua đó, mình cũng nhận ra rằng khi xây dựng ứng dụng đám mây thực tế, viết cho code chạy thành công chỉ là một phần nhỏ. Kiến trúc bảo mật bao quanh các tài nguyên đám mây đó đóng vai trò sống còn.
### KẾT LUẬN
Các tài liệu về Zero Trust và Least Privilege đã mang lại cho mình góc nhìn rất sâu sắc về việc tái cấu trúc bảo mật trên AWS.
Thay vì dựng một tường lửa lớn bên ngoài và để mọi thứ bên trong giao tiếp tự do, AWS hướng dẫn cách liên tục xác minh và thu hẹp đặc quyền truy cập cho từng dịch vụ. Đặc biệt, việc kết hợp Quản lý Danh tính và Mạng loại bỏ hoàn toàn những điểm yếu lớn nhất của mô hình bảo mật truyền thống.
Theo mình, đây là tư duy thiết yếu mà bất kỳ ai đang học AWS hoặc DevOps cũng nên khám phá để áp dụng nguyên lý bảo mật trực tiếp vào các bài toán doanh nghiệp thực tế.
### Tài liệu tham khảo
[1] AWS Security - Zero Trust on AWS: https://aws.amazon.com/security/zero-trust/
[2] Zero Trust Security in AWS: Protecting Modern Cloud Infrastructure: https://builder.aws.com/content/3J2jVMOX6TBxqaso1EDDmXZxa8S/zero-trust-security-in-aws-protecting-modern-cloud-infrastructure
[3] Understanding Zero Trust principles - AWS Prescriptive Guidance: https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-zero-trust-architecture/zero-trust-principles.html
![](b1.jpg)

Link blog: https://www.facebook.com/groups/660548818043427/user/100053180442383