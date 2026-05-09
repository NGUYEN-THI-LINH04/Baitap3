# Baitap3
Phát triển ứng dụng nguồn mở
# Môn: Phát triển ứng dụng với mã nguồn mở-TEE0421
Lớp: 58KTPM

Bài tập 03:

# SỬ DỤNG WORDPRESS ĐỂ TẠO WEB SITE

## deadline : 23h59 ngày 12 tháng 5 năm 2026.

1. SỬ DỤNG DOCKER TRÊN UBUNTU ĐỂ TẠO docker ccompose chứa:

- Mariadb: sử dụng image: mariadb:latest để làm hệ quản trị csdl cho wordpress
- Phpmyadmin: sư dụng image: phpmyadmin:latest để đăng nhập vào mariadb rồi tạo csdl trống (chỉ để xem, ko cần tạo bảng từ đây, wordpress sẽ làm hết)
- WordPress: Sử dụng image: wordpress:latest, truyền các tham số môi trường cho wordpress là các thông tin truy cập csdl mariadb, tạo bởi Phpmyadmin

2. Yêu cầu: sau khi có 3 service này trong file docker-compose.yml :

- Cấu hình để hệ thống chạy
- Sử dụng cloudflare tunnel để public web này lên 1 sub-domain
- Tạo 1 bài viết trong wordpress giới thiệu về bản thân sinh viên: thông tin cá nhân, sở thích, ... bài viết có thể chứa hình ảnh, âm thanh, video, ...
- Tạo 1 bài viết trong wordpress giới thiệu về ngành học mà em yêu thích trong trường TNUT. bài viết phải chứa hình ảnh, video, ...
- Nhận xét việc sử dụng mã nguồn mở wordpress để tạo website (tốn công sức thế nào, dễ/khó dùng ra sao, tốn kém tài nguyên(ssh/ram) của máy chủ ra sao,....)

# BÀI LÀM
- TẠO THƯ MỤC WORDPRESS
   + Tạo project mới: mkdir ~/wordpress_project -> cd ~/wordpress_project

<img width="613" height="67" alt="image" src="https://github.com/user-attachments/assets/b66d7709-cb28-405c-919d-0ca4caa9aeb0" />

- TẠO FILE docker-compose.yml

  <img width="958" height="1023" alt="Screenshot 2026-05-09 162204" src="https://github.com/user-attachments/assets/9e0dc2c1-df2e-488d-bea9-605900ff366d" />

- CHẠY WORDPRESS
  + chạy: docker compose up -d
- KIỂM TRA CONTAINER
  + chạy: docker ps

<img width="971" height="541" alt="Screenshot 2026-05-09 162344" src="https://github.com/user-attachments/assets/6336556f-2ac1-4273-9d9c-03d5ed94232c" />

- MỞ WORDPRESS

  + mở link: http://192.168.1.10:8082

<img width="1920" height="1080" alt="Screenshot 2026-05-09 162649" src="https://github.com/user-attachments/assets/9eb4c049-5f46-494f-8abf-6a3dd5c7a9b3" />

<img width="1920" height="1080" alt="Screenshot 2026-05-09 162708" src="https://github.com/user-attachments/assets/da66c6ed-5997-49c6-8dbd-931a859d4495" />

- Kiểm tra phpMyAdmin

   + mở link:http://192.168.1.10:8081

     <img width="972" height="1077" alt="Screenshot 2026-05-09 183401" src="https://github.com/user-attachments/assets/f835e17e-ff51-4929-b0c3-d2ac185d3442" />

- Sử dụng cloudflare tunnel để public web này lên 1 sub-domain
   + cloudflared --version
   + LOGIN CLOUDFLARE: cloudflared tunnel login
     
     <img width="876" height="75" alt="image" src="https://github.com/user-attachments/assets/6fa620cb-54b8-43e6-919e-d2ae0f36d83e" />

- TẠO TUNNEL
    + chạy: cloudflared tunnel create wordpress-tunnel
- Tạo file config: nano ~/.cloudflared/config.yml

     <img width="951" height="561" alt="image" src="https://github.com/user-attachments/assets/f17c5a14-7531-4570-b6a6-3f60b6fd97f6" />

- TẠO DNS: cloudflared tunnel route dns wordpress-tunnel tunnel.nguyenthilinhk58.id.vn

     <img width="936" height="105" alt="image" src="https://github.com/user-attachments/assets/787eabbf-e02d-43b6-8011-2787da740c5f" />

- Vào Wordpess -> cài đặt -> tổng quan và sửa URL

     <img width="1094" height="561" alt="image" src="https://github.com/user-attachments/assets/05887a1f-6123-4ca3-a2ac-69ecf212d91b" />

- CHẠY TUNNEL: cloudflared tunnel run wordpress-tunnel sau đó truy cập vào: https://tunnel.nguyenthilinhk58.id.vn

     <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d5110250-5f12-43d0-bb61-af02d7dcb53d" />

- Bây giờ làm nội dụng bài tập

   + Đăng nhập admin -> Mở https://tunnel.nguyenthilinhk58.id.vn/wn-admin
 
   + Tạo 1 bài viết trong wordpress giới thiệu về bản thân sinh viên: thông tin cá nhân, sở thích, ... bài viết có thể chứa hình ảnh, âm thanh, video, ...

     <img width="1920" height="1080" alt="Screenshot 2026-05-09 180921" src="https://github.com/user-attachments/assets/eb08ebc9-3b43-4556-8397-928e8ed41790" />

      <img width="828" height="1792" alt="image" src="https://github.com/user-attachments/assets/2d0ab88a-c34e-4c2a-840a-e228d7ceb97c" />

     <img width="828" height="1792" alt="image" src="https://github.com/user-attachments/assets/44c24879-9714-4248-9c98-d6072afcbab5" />

   + Tạo 1 bài viết trong wordpress giới thiệu về ngành học mà em yêu thích trong trường TNUT. bài viết phải chứa hình ảnh, video, ...

     <img width="1920" height="1080" alt="Screenshot 2026-05-09 180908" src="https://github.com/user-attachments/assets/88f93693-3aac-4537-8c1f-139df558b4d6" />

     <img width="828" height="1792" alt="image" src="https://github.com/user-attachments/assets/9d9c3d7e-21f8-452c-a834-03e27fbd034a" />

     <img width="828" height="1792" alt="image" src="https://github.com/user-attachments/assets/6f9d91f0-344c-4cc1-a728-b1633d9d667b" />

 ## Nhận xét việc sử dụng mã nguồn mở wordpress để tạo website (tốn công sức thế nào, dễ/khó dùng ra sao, tốn kém tài nguyên(ssh/ram) của máy chủ ra sao,....)

- WordPress là một mã nguồn mở mạnh và phổ biến giúp tạo website nhanh chóng mà không cần lập trình quá nhiều. Khi kết hợp với Docker Compose, việc triển khai WordPress trở nên thuận tiện hơn vì có thể quản lý MariaDB, PhpMyAdmin và WordPress bằng container.

- Ưu điểm:

* Cài đặt nhanh
* Dễ sử dụng
* Có nhiều plugin và theme
* Hỗ trợ đăng bài viết, ảnh, video dễ dàng

- Nhược điểm:

* Tốn RAM và tài nguyên hơn website tĩnh
* Nếu dùng nhiều plugin website có thể chậm
* Cần cấu hình bảo mật khi public lên Internet

+ Qua bài thực hành em học được cách sử dụng Docker Compose, quản lý container, cấu hình WordPress với MariaDB và public website bằng Cloudflare Tunnel.


  
