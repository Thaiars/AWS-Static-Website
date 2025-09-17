# Triển khai Website Tĩnh trên AWS với CloudFront và WAF
##  Giới thiệu
Dự án này trình bày cách triển khai và bảo mật một website tĩnh sử dụng Amazon Web Services (AWS).  
Mục tiêu: Xây dựng từ đầu đến cuối để hiểu về triển khai hạ tầng cloud, tối ưu hiệu năng và bảo mật web.

##  Kiến trúc hệ thống
- Amazon S3 → Lưu trữ và host file tĩnh (HTML/CSS).  
- Amazon CloudFront → CDN toàn cầu giúp cache và tăng tốc website.  
- AWS WAF → Bảo vệ website trước các mối đe dọa phổ biến (SQL Injection, XSS, IP ẩn danh).  
##  Các bước triển khai
1. Tạo S3 bucket để host website tĩnh.  
   - Upload file HTML/CSS/JS.  
   - Bật chế độ static website hosting.  

2. Cấu hình CloudFront  
   - Chỉ định S3 bucket làm origin.  
   - Kích hoạt Origin Access Control để tăng bảo mật.  
   - Cấu hình cache behavior.  

3. Thêm AWS WAF Web ACL  
   - Gắn vào CloudFront distribution.  
   - Kích hoạt các nhóm rule có sẵn (Managed Rules):  
     - Core Rule Set (OWASP)  
     - Anonymous IP List  
     - Amazon IP Reputation List  
 
4. Kiểm thử 
   - Truy cập domain CloudFront 
   - Gửi request giả lập tấn công SQL Injection.  
   - Kiểm tra log trong WAF → thấy request bị block.  

##  Bảo mật
- WAF tự động lọc request độc hại.  
- HTTPS dùng chứng chỉ mặc định của CloudFront (không dùng ACM để tiết kiệm chi phí).  
- Route 53 không sử dụng, thay bằng domain CloudFront.  

##  Kết quả
- Website được triển khai thành công trên AWS, phân phối qua CDN.  
- Hệ thống có khả năng chống tấn công web cơ bản nhờ WAF.  
- Trải nghiệm thực tế với **S3, CloudFront, WAF, logging**.  

##  Nội dung repo
- `README.md` → tài liệu chi tiết dự án.  
- `/docs` → chứa hình minh họa (screenshot S3, CloudFront, WAF).  

## Bài học rút ra
- Cách triển khai website tĩnh quy mô lớn bằng AWS.  
- Cách tích hợp dịch vụ bảo mật (WAF) vào ứng dụng web.  
- Tầm quan trọng của logging & monitoring trong hệ thống cloud.
