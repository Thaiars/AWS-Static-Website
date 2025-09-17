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
 <img width="1847" height="876" alt="Screenshot 2025-09-17 161118" src="https://github.com/user-attachments/assets/05791c8f-fc4b-4941-8563-654b339c0e8e" />
 
2. Cấu hình CloudFront  
   - Chỉ định S3 bucket làm origin.  
   - Kích hoạt Origin Access Control để tăng bảo mật.  
   - Cấu hình cache behavior.  
<img width="1838" height="815" alt="Screenshot 2025-09-17 161319" src="https://github.com/user-attachments/assets/de2d476d-710e-40a4-8cf3-87aaba0cd264" />

3. Thêm AWS WAF   
   - Gắn vào CloudFront distribution.  
   - Sử dụng các nhóm rule có sẵn (Managed Rules):  
     - Core Rule Set (OWASP)  
     - Anonymous IP List  
     - Amazon IP Reputation List  
 <img width="1829" height="810" alt="Screenshot 2025-09-17 161442" src="https://github.com/user-attachments/assets/4782fcce-e088-4c9a-ab79-418a23c0c27b" />

4. Kiểm thử 
   - Truy cập domain CloudFront 
   - Gửi request giả lập tấn công SQL Injection.  
   - Kiểm tra log trong WAF và thấy request bị chặn.  
<img width="1849" height="955" alt="Screenshot 2025-09-17 161529" src="https://github.com/user-attachments/assets/0cf23edf-6312-4ad1-b542-b5a8351509b6" />

# Bảo mật
- WAF tự động lọc request độc hại.  
- HTTPS dùng chứng chỉ mặc định của CloudFront (không dùng ACM để tiết kiệm chi phí).  
- Route 53 không sử dụng, thay bằng domain CloudFront.  

# Kết quả
- Website được triển khai thành công trên AWS, phân phối qua CDN.  
- Hệ thống có khả năng chống tấn công web cơ bản nhờ WAF.  
- Trải nghiệm thực tế với **S3, CloudFront, WAF, logging**.  

## Bài học rút ra
- Cách triển khai website tĩnh quy mô lớn bằng AWS.  
- Cách tích hợp dịch vụ bảo mật (WAF) vào ứng dụng web.  
- Tầm quan trọng của logging & monitoring trong hệ thống cloud.
