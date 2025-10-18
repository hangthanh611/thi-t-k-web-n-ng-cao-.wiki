# User story 3: Module 1 
# 1.6: Giới Thiệu Laravel
* Laravel là một framework PHP mã nguồn mở được thiết kế để giúp việc phát triển ứng dụng web trở nên nhanh chóng, dễ bảo trì và linh hoạt. 
* Nó tuân theo mô hình MVC (Model – View – Controller), giúp tách biệt rõ ràng giữa xử lý dữ liệu, giao diện và logic điều khiển.

Ưu điểm chính của Laravel:
✅ Cú pháp rõ ràng, dễ đọc, dễ học.
✅ Tích hợp nhiều tính năng mạnh như: Routing, Authentication, Eloquent ORM, Blade Template Engine.
✅ Có hệ thống migration giúp quản lý cơ sở dữ liệu dễ dàng.
✅ Cộng đồng lớn và nhiều tài liệu hỗ trợ.

Ví dụ thực tế: Laravel được dùng để phát triển các website bán hàng, hệ thống quản trị nội dung, API cho mobile app, hoặc các hệ thống nội bộ doanh nghiệp.


# 1.7: Cài đặt môi trường phát triển laravel
1.Yêu cầu hệ thống

Để chạy được Laravel, bạn cần:
* PHP ≥ 8.1
* Composer (trình quản lý thư viện PHP)
* MySQL hoặc MariaDB
* Web server: Apache hoặc Nginx
* Node.js (nếu muốn dùng với Vite hoặc frontend build)

2.Các bước cài đặt

Bước 1: Cài Composer
Truy cập ⁦https://getcomposer.org⁩ và cài đặt theo hướng dẫn cho hệ điều hành của bạn.
Kiểm tra:
```
composer -v
```
Bước 2: Tạo project Laravel mới
```
composer create-project laravel/laravel myapp
```
Bước 3: Di chuyển vào thư mục dự án 
```
cd myapp
```
Bước 4: Chạy ứng dụng
```
php artisan serve
```
Kết quả:
Laravel sẽ chạy tại địa chỉ ⁦http://127.0.0.1:8000⁩.

3.Công cụ hỗ trợ
		-Visual Studio Code: soạn thảo code.
		-XAMPP / Laragon: hỗ trợ server và MySQL.
		-Postman: kiểm thử API.
		-GitHub: quản lý phiên bản mã nguồn.
# 1.8: Cấu trúc Code Laravel
Sau khi cài đặt, Laravel có cấu trúc thư mục như sau:
```
example-app/
├── app/               # Code chính (Models, Controllers, Policies...)
├── bootstrap/         # File bootstrap ứng dụng
├── config/            # File cấu hình
├── database/          # Migration, Seeder, Factory
├── public/            # Public assets, index.php
├── resources/         # View (Blade), assets, lang
├── routes/            # Định nghĩa route (web.php, api.php...)
├── storage/           # Cache, logs, uploads
├── tests/             # Unit/Feature tests
└── vendor/            # Thư viện Composer
```
# Vai trò chính
app/: chứa logic chính của ứng dụng.
Models: ánh xạ bảng DB.
Http/Controllers: xử lý request.
Http/Middleware: lọc request/response.
routes/web.php: định nghĩa URL cho web.
resources/views: chứa Blade template.
database/migrations: định nghĩa cấu trúc DB.
1.8.1 Ví dụ minh họa về cấu trúc Laravel

Giả sử ta muốn tạo một trang web hiển thị “Chào mừng đến với Laravel Framework”.

1.Định nghĩa Route
2.Tạo Controller
app/Http/Controllers/WelcomeController.php
```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class WelcomeController extends Controller
{
    public function index()
    {
        $framework = "Laravel Framework";
        return view('welcome', ['framework' => $framework]);
    }
}
```
3.Tạo View
```
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Trang chào mừng</title>
</head>
<body>
    <h1>Chào mừng bạn đến với {{ $framework }}!</h1>
</body>
</html>
```