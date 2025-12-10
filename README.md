# Thông tin về Tác giả
- Đặng Kỳ Chi
- Email: dangkychi@gmail.com

# Hướng dẫn cách sử dụng dự án
## Step 1: Clone source dự án
Thực thi câu lệnh sau:
```
git clone https://github.com/dangkychi/ecomerce.git
```

## Step 2: Khởi tạo, kết nối database
- php 7.3 -> 8.0
- composer install

Hiệu chỉnh file .env
```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ecomerce
DB_USERNAME=root
DB_PASSWORD=
```

## Step 3: Tạo database, thực hiện migrate
- Tạo database <ecomerce>, chuẩn bảng mã `utf8mb4_unicode_ci`
- Thực thi câu lệnh khởi tạo cấu trúc bảng
```
php artisan migrate
```

## Step 4: tạo dữ liệu mẫu
- Thực thi câu lệnh tạo dữ liệu mẫu
```
php artisan db:seed
```

## Step 5: tạo domain ảo
- tạo domain ảo trỏ tới thẳng thư mục public (vd: http://localhost:82/ - dùng xampp hoặc laragon)
- khởi chạy theo domain ảo đã setup, generate app_key (nếu web yêu cầu)

## Step 6: thông tin tài khoản truy cập hệ thống
Tài khoản Admin:
nhanvien@gmail.com / 123456

Tài khoản Khách hàng:
khachhang@gmail.com / 123456

- Nếu là tài khoản nhân viên thì hệ thống sẽ tự động chuyển vào trang quản lý
