# Baitap3
Phát triển ứng dụng nguồn mở
# Môn: Phát triển ứng dụng với mã nguồn mở-TEE0421
Lớp: 58KTPM

Bài tập 03:

SỬ DỤNG WORDPRESS ĐỂ TẠO WEB SITE
deadline : 23h59 ngày 12 tháng 5 năm 2026.
Link gửi bài: Tại đây
SỬ DỤNG DOCKER TRÊN UBUNTU ĐỂ TẠO docker ccompose chứa:
Mariadb: sử dụng image: mariadb:latest để làm hệ quản trị csdl cho wordpress
Phpmyadmin: sư dụng image: phpmyadmin:latest để đăng nhập vào mariadb rồi tạo csdl trống (chỉ để xem, ko cần tạo bảng từ đây, wordpress sẽ làm hết)
WordPress: Sử dụng image: wordpress:latest, truyền các tham số môi trường cho wordpress là các thông tin truy cập csdl mariadb, tạo bởi Phpmyadmin
Yêu cầu: sau khi có 3 service này trong file docker-compose.yml :
Cấu hình để hệ thống chạy
Sử dụng cloudflare tunnel để public web này lên 1 sub-domain
Tạo 1 bài viết trong wordpress giới thiệu về bản thân sinh viên: thông tin cá nhân, sở thích, ... bài viết có thể chứa hình ảnh, âm thanh, video, ...
Tạo 1 bài viết trong wordpress giới thiệu về ngành học mà em yêu thích trong trường TNUT. bài viết phải chứa hình ảnh, video, ...
Nhận xét việc sử dụng mã nguồn mở wordpress để tạo website (tốn công sức thế nào, dễ/khó dùng ra sao, tốn kém tài nguyên(ssh/ram) của máy chủ ra sao,....)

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


