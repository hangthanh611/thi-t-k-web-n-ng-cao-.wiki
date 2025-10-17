# user story 1:Module 1
# PHP
# 1.1 Giới thiệu về PHP
## PHP (Hypertext Preprocessor) là ngôn ngữ lập trình phía server (server‑side) phổ biến để phát triển ứng dụng web. Một số điểm chính:

* Được thiết kế để nhúng vào HTML và xử lý request trên server.
* Thường chạy trong ngăn xếp LAMP/LEMP (Linux, Apache/Nginx, MySQL/MariaDB, PHP).
* Phiên bản hiện đại (PHP 7, PHP 8) có hiệu năng tốt, hỗ trợ kiểu tường minh, arrow functions, match expression...
* Laravel là một framework PHP hiện đại dựa trên nhiều đặc tính của PHP và khuyến khích lập trình theo mô hình MVC.

```
<?php
echo "Xin chào, chào mừng bạn đến với PHP!";
?>
```


# 1.2 Cú pháp PHP

Cú pháp PHP rất gần gũi và dễ hiểu, đặc biệt đối với người mới học lập trình web.

1. Thẻ mở và đóng
Mã PHP được bao trong cặp thẻ ```<?php ... ?>```, phần nằm trong đó sẽ được máy chủ xử lý trước khi gửi kết quả ra trình duyệt.

2.Biến và kiểu dữ liệu
Biến trong PHP bắt đầu bằng dấu ``$`` và có thể chứa nhiều loại dữ liệu khác nhau: số, chuỗi, mảng, boolean, đối tượng,…

```
<?php
$name = "Hằng";
$age = 20;
echo "$name năm nay $age tuổi.";
?>
```


3.Comment (chú thích)
PHP hỗ trợ nhiều cách viết chú thích:


```
// Đây là chú thích 1 dòng
Đây cũng là chú thích 1 dòng
/* Đây là chú thích
nhiều dòng */
```

4. Heredoc và Nowdoc
Hai cú pháp này cho phép khai báo chuỗi nhiều dòng, thường dùng khi cần in văn bản hoặc HTML dài.
```
$text = <<<EOT
Dòng 1
Dòng 2: $name
EOT;

$raw = <<<'EOT'
Dòng raw, biến không nội suy: $name
EOT;
```
# 1.3 Cấu trúc điều khiển PHP
Cấu trúc điều khiển giúp PHP xử lý các điều kiện và vòng lặp linh hoạt hơn.

## 1. If / Else
Dùng để kiểm tra điều kiện:
```
if ($score >= 50) {
    echo "Đậu!";
} else {
    echo "Rớt!";
}
```
## 2. Switch
Thích hợp khi cần kiểm tra nhiều trường hợp khác nhau:
```
switch ($day) {
    case "Monday":
        echo "Đầu tuần mới!";
        break;
    case "Friday":
        echo "Sắp cuối tuần rồi!";
        break;
    default:
        echo "Một ngày bình thường.";
}
```
## 3. Vòng lặp
PHP hỗ trợ nhiều loại vòng lặp:
		-	for: Lặp theo số lần xác định.
		-	while và do-while: Lặp khi điều kiện đúng.
		-	foreach: Duyệt qua các phần tử của mản
```
// for
for ($i = 0; $i < 5; $i++) {
    echo $i;
}

// while
$i = 0;
while ($i < 5) {
    echo $i++;
}

// do-while
do {
    echo "thực hiện ít nhất 1 lần";
} while (false);

// foreach
$fruits = ['apple', 'banana'];
foreach ($fruits as $index => $fruit) {
    echo "$index - $fruit";
}
```
# 1.4 Hàm
Hàm (Function) là khối mã thực hiện một nhiệm vụ cụ thể, giúp chương trình gọn gàng và dễ bảo trì hơn.
```
function tong($a, $b) {
    return $a + $b;
}
echo tong(5, 7); // Kết quả: 12
```
1.  Kiểu tham số và kiểu trả về
PHP cho phép định nghĩa kiểu dữ liệu cho tham số và kết quả trả về (từ PHP 7 trở đi).

2. Tham số biến động (Variadic) & Named arguments (PHP 8)
		-	Variadic: cho phép truyền nhiều tham số tùy ý.
		-	Named arguments: gọi hàm bằng cách chỉ định tên tham số, giúp dễ đọc và tránh nhầm lẫn.

3. Hàm vô danh (Anonymous function) và Arrow function
Các dạng hàm rút gọn, thường dùng trong lập trình hiện đại và xử lý dữ liệu.
```
$square = fn($x) => $x * $x;
echo $square(5); // Kết quả: 25
```
# 1.5 Vai trò của PHP trong phát triển Web
1.Xử lý phía server (Server-side):
PHP tiếp nhận dữ liệu từ người dùng, xử lý logic và trả về kết quả cho trình duyệt.
```
<?php
// Ví dụ: Hiển thị thời gian hiện tại trên server
date_default_timezone_set("Asia/Ho_Chi_Minh");
echo "<h3>Thời gian hiện tại trên máy chủ:</h3>";
echo date("H:i:s - d/m/Y");
?>
```
2.Tích hợp cơ sở dữ liệu:
PHP thường kết hợp với MySQL để lưu trữ và truy xuất dữ liệu động (ví dụ: website bán hàng, blog).
```
<?php
// Kết nối đến cơ sở dữ liệu MySQL
$conn = new mysqli("localhost", "root", "", "ql_sinhvien");

// Kiểm tra kết nối
if ($conn->connect_error) {
    die("Kết nối thất bại: " . $conn->connect_error);
}

// Lấy danh sách sinh viên
$sql = "SELECT id, hoten FROM sinhvien";
$result = $conn->query($sql);

echo "<h3>Danh sách sinh viên:</h3>";
if ($result->num_rows > 0) {
    while($row = $result->fetch_assoc()) {
        echo "ID: " . $row["id"]. " - Họ tên: " . $row["hoten"]. "<br>";
    }
} else {
    echo "Không có dữ liệu";
}

$conn->close();
?>
```
3.Xử lý form và bảo mật cơ bản:
PHP giúp lấy dữ liệu từ form, lọc thông tin đầu vào, và thực hiện các bước bảo mật như mã hóa mật khẩu.
```
<?php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    // Làm sạch dữ liệu đầu vào để tránh XSS
    $name = htmlspecialchars($_POST["name"]);
    echo "Xin chào, " . $name . "!";
}
?>

<form method="POST">
    Nhập tên của bạn: <input type="text" name="name">
    <input type="submit" value="Gửi">
</form>
```
4.PHP và Framework (Laravel):
Laravel là framework phổ biến nhất của PHP, giúp lập trình viên xây dựng ứng dụng nhanh hơn với mô hình MVC (Model–View–Controller).
```
<?php
// Mô phỏng Controller xử lý yêu cầu
function getUserProfile($id) {
    // Giả lập dữ liệu từ "Model"
    $users = [
        1 => "Nguyễn Văn A",
        2 => "Trần Thị B",
        3 => "Lê Văn C"
    ];

    // Trả về "View"
    if (array_key_exists($id, $users)) {
        echo "<h3>Thông tin người dùng</h3>";
        echo "ID: $id <br> Họ tên: " . $users[$id];
    } else {
        echo "Không tìm thấy người dùng!";
    }
}

// Gọi hàm mô phỏng Controller
getUserProfile(2);
?>
```
5.Vai trò thực tế:
PHP vẫn được sử dụng trong hàng triệu website như Facebook (phiên bản đầu), Wikipedia, WordPress,… thể hiện sức mạnh và độ tin cậy của ngôn ngữ này.
```
<?php
$products = ["Áo thun", "Quần jean", "Giày thể thao"];

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $new = htmlspecialchars($_POST["product"]);
    $products[] = $new;
}

echo "<h3>Danh sách sản phẩm:</h3><ul>";
foreach ($products as $item) {
    echo "<li>$item</li>";
}
echo "</ul>";
?>

<form method="POST">
    Thêm sản phẩm mới: <input type="text" name="product">
    <input type="submit" value="Thêm">
</form>
```
# user story 2:kết quả chương trình