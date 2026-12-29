---
title: "Kiến trúc hệ thống trên AWS"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---



Kiến trúc tham chiếu tách giao diện web, xử lý nghiệp vụ và lưu trữ dữ liệu. Trình duyệt tải giao diện React, sau đó gửi yêu cầu dữ liệu đến API. Lambda xử lý yêu cầu và đọc hoặc ghi dữ liệu trong DynamoDB.

![Kiến trúc AWS tham chiếu của PlavSky](/images/5-Workshop/5.3-frontend/hahaha.jpg)

Sơ đồ gồm hai phần chính là luồng chính và các thành phần hỗ trợ.

## Các thành phần

| Thành phần | Vai trò |
|---|---|
| S3 và CloudFront | Lưu và phân phối tệp frontend theo thiết kế hosting. |
| API Gateway | Tiếp nhận yêu cầu HTTP của ứng dụng. |
| Lambda | Xử lý các nghiệp vụ học tập, lớp học và bài tập. |
| DynamoDB | Lưu tài khoản và các bản ghi nghiệp vụ. |
| Cognito | Cung cấp dịch vụ đăng nhập trong chế độ AWS. |
| SQS và EventBridge | Hỗ trợ xử lý thông báo và sự kiện theo thiết kế. |
| CloudWatch | Theo dõi log và chỉ số vận hành. |
| IAM | Quản lý vai trò và quyền của các thành phần AWS. |
| AWS SAM | Mô tả hạ tầng serverless bằng template và hỗ trợ quá trình build, triển khai. |

## Luồng nộp bài

1. Học sinh nhập câu trả lời trên giao diện.
2. Frontend gửi bài nộp qua API Gateway.
3. Lambda xử lý bài nộp và cập nhật bản ghi trong DynamoDB.
4. Giao diện hiển thị kết quả trả về. Giáo viên có thể mở danh sách bài nộp để xem xét.

Sơ đồ là kiến trúc tham chiếu. Cách phân phối frontend và luồng sự kiện cần đối chiếu với môi trường AWS được triển khai.
