# 📘 Bài học : PHP và Laravel

## Mục tiêu
- [ ] Hiểu PHP là gì và dùng để làm gì
- [ ] Mục tiêu 2:
- [ ] Mục tiêu 3

## Nội dung chính
1. Chủ đề A :PHP
2. Chủ đề B :Laravel
3. Chủ đề C :

## Thực hành
# 1.1. Giới thiệu PHP

***
PHP (Hypertext Preprocessor) là ngôn ngữ lập trình server-side phổ biến nhất hiện nay.
Ban đầu ra đời để phát triển web động, nay PHP còn được dùng để xây dựng API backend, ứng dụng quản lý, và nhiều hệ thống lớn.
Đặc điểm chính:
- Mã PHP được thực thi trên server, trả về HTML cho trình duyệt.
- Dễ học, dễ triển khai.
- Tích hợp tốt với nhiều cơ sở dữ liệu (MySQL, PostgreSQL, SQLite...).
- Có nhiều framework mạnh mẽ: Laravel, Symfony, CodeIgniter...

1.2. Cú pháp PHP cơ bản
`<?php
  // Mã PHP
  echo "Xin chào!";
?>`

1.3. Biến

``<?php
  $name = "Hang";
  $age = 20;
  echo "Tên tôi là $name, $age tuổi";
?>``

1.4. Kiểu dữ liệu chính
- Chuỗi (string)
- Số nguyên (integer), số thực (float)
- Boolean (true/false)
- Mảng (array)
- Đối tượng (object)


1.5 Trong PHP, các nhóm cấu trúc điều khiển chính gồm:
Rẽ nhánh: if, if-else, elseif, switch-case.
Lặp: for, while, do-while, foreach.
Nhảy: break, continue, exit/die.


1.6 Hàm
Hàm: khối lệnh dùng nhiều lần, giúp code ngắn gọn và dễ bảo trì.

`function tenHam($thamso = giatri) {
    // code
    return ketqua;
}
`


1.7 Vai trò của PHP trong ứng dụng web
- Ngôn ngữ xử lý phía server
PHP chạy trên máy chủ, xử lý logic rồi trả về HTML cho trình duyệt.
- Kết nối cơ sở dữ liệu
PHP dễ dàng làm việc với MySQL, MariaDB, PostgreSQL… để lưu trữ và truy xuất dữ liệu.
- Xử lý biểu mẫu (form)
Lấy dữ liệu người dùng nhập (login, đăng ký, đặt hàng…) và xử lý.
- Quản lý phiên & cookie
Dùng để đăng nhập, giỏ hàng, cá nhân hóa trải nghiệm.
- Tạo nội dung động
Sinh ra các trang web thay đổi theo dữ liệu (ví dụ: trang tin tức, sản phẩm).
- Hỗ trợ framework mạnh mẽ
Laravel, Symfony, CodeIgniter… giúp phát triển ứng dụng web nhanh, bảo mật, dễ mở rộng.
📌 Kết luận:
PHP là nền tảng quan trọng trong phát triển web động, giúp ứng dụng web tương tác, lưu trữ dữ liệu, bảo mật và dễ mở rộng.


2.1 Giới thiệu Laravel:

*** Laravel là một framework PHP mã nguồn mở, dùng để phát triển ứng dụng web theo mô hình MVC (Model – View – Controller).
Nó được tạo ra để giúp lập trình viên viết code nhanh hơn, rõ ràng hơn và bảo trì dễ dàng hơn.
Laravel có cú pháp ngắn gọn, hiện đại và tích hợp nhiều tính năng mạnh mẽ.
Laravel là framework PHP mạnh mẽ, hiện đại, giúp xây dựng ứng dụng web nhanh, bảo mật, dễ bảo trì và được cộng đồng dùng rất rộng rãi.
