[text](url): Module 1
[text](url):PHP
[text](url):1.1 Giới thiệu về PHP
****PHP (Hypertext Preprocessor) là ngôn ngữ lập trình phía server (server‑side) phổ biến để phát triển ứng dụng web. Một số điểm chính:

* Được thiết kế để nhúng vào HTML và xử lý request trên server.
* Thường chạy trong ngăn xếp LAMP/LEMP (Linux, Apache/Nginx, MySQL/MariaDB, PHP).
* Phiên bản hiện đại (PHP 7, PHP 8) có hiệu năng tốt, hỗ trợ kiểu tường minh, arrow functions, match expression...
* Laravel là một framework PHP hiện đại dựa trên nhiều đặc tính của PHP và khuyến khích lập trình theo mô hình MVC.
```<?php
echo "Xin chào, chào mừng bạn đến với PHP!";
?>```
[text](url):1.2 Cú pháp PHP
Cú pháp PHP rất gần gũi và dễ hiểu, đặc biệt đối với người mới học lập trình web.

****Thẻ mở và đóng
Mã PHP được bao trong cặp thẻ ```<?php ... ?>```, phần nằm trong đó sẽ được máy chủ xử lý trước khi gửi kết quả ra trình duyệt.

****Biến và kiểu dữ liệu
Biến trong PHP bắt đầu bằng dấu ``$`` và có thể chứa nhiều loại dữ liệu khác nhau: số, chuỗi, mảng, boolean, đối tượng,…
```<?php
$name = "Hằng";
$age = 20;
echo "$name năm nay $age tuổi.";
?>```
****Comment (chú thích)
PHP hỗ trợ nhiều cách viết chú thích:
```// Đây là chú thích 1 dòng
Đây cũng là chú thích 1 dòng
/* Đây là chú thích
nhiều dòng */```
****Heredoc và Nowdoc
Hai cú pháp này cho phép khai báo chuỗi nhiều dòng, thường dùng khi cần in văn bản hoặc HTML dài.
[text](url):1.3 Cấu trúc điều khiển PHP

[text](url):1.4 Hàm
[text](url):1.5 Vai trò của PHP trong phát triển Web