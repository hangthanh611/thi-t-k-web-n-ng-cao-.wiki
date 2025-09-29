# 📘 Bài học : PHP và Laravel

[text](url)User Story 1:

The goal was to understand the foundational syntax of PHP and its usage in writing dynamic and efficient PHP code.

Key Points Covered:

PHP Tags: PHP code is enclosed within tags, and = ?> for short echo syntax.

Variables: Variables in PHP begin with the $ symbol, followed by the variable name.

Statements & Semicolons: PHP statements end with semicolons (;), signaling the end of an instruction.

Data Types: PHP supports a variety of data types, including strings, integers, booleans, arrays, and objects.

Control Structures: If-else, loops (for, while, foreach), and switch statements were also discussed.

Functions: Functions are defined using the function keyword followed by a name and parentheses for parameters.

`<?php
$say = "hello";

<?php`

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class testController extends Controller
`{
    public function index(){

        $hang = "Hang say Hello";
        echo $hang;
    return view('testView');
    }
    
}`
* Review Outcome: The user story was successfully completed. All the key elements of PHP syntax were clearly understood, including variables, operators, loops, and control structures. php Syntax

***

[text](url)User Story 2:

php programming Control The goal of this user story was to explore how PHP manages program flow, including loops, conditional statements, and function control.

Key Points Covered:

If Statements: Used to execute code based on conditions.

Switch Case: A control structure that allows multi-way branching.

Loops: Loops like for, while, and foreach were explored to execute repetitive tasks.

Break & Continue: These keywords allow control over the flow of loops, with break exiting the loop and continue skipping to the next iteration.

Function Calls: Functions were discussed as a method for breaking up code into reusable pieces, with the return statement used to output values.

Review Outcome: The task was completed successfully. All concepts related to control structures in PHP were covered effectively, and understanding of how to manage control flow in PHP was demonstrated.


`<?php

$age = 20;`


`if ($age >= 18) {
    echo "Bạn đủ tuổi trưởng thành!";
} else {
    echo "Bạn chưa đủ tuổi trưởng thành.";
}
?>`

***
[text](url)User Story 3:

Methods This user story focused on understanding PHP methods, which are essential for structuring and organizing code, particularly in object-oriented programming.

Key Points Covered:

Defining Methods: Methods are functions defined inside classes in PHP and are used to define behaviors for objects.

Public, Private, and Protected Methods: PHP supports different access modifiers for methods, allowing for the restriction or exposure of functionality.

Static Methods: Methods that belong to the class itself, rather than to instances of the class.

Constructor and Destructor: Special methods for initializing and cleaning up objects (__construct, __destruct).

_ Calling Methods: Methods are invoked using the object or the class name, depending on whether they are instance or static methods.

Review Outcome: This user story was completed successfully. The concept of methods, including access modifiers and static methods, was well understood.

`<?php
class Calculator {
    
    public function add($a, $b) {
        return $a + $b;
    }

    public function subtract($a, $b) {
        return $a - $b;
    }
}

$calc = new Calculator();

// Gọi phương thức add
echo "Kết quả cộng: " . $calc->add(5, 3) . "<br>";  

// Gọi phương thức subtract
echo "Kết quả trừ: " . $calc->subtract(5, 3);  // 
?>`


***

[text](url)User Story 4:

Php in Web App Development This user story emphasized the role of PHP in the broader context of web application development.

Key Points Covered:

Dynamic Content Generation: PHP is widely used to generate dynamic web pages by embedding PHP code within HTML.

Database Interaction: PHP works seamlessly with MySQL (or other databases) for CRUD operations (Create, Read, Update, Delete).

Sessions and Cookies: PHP handles user sessions and cookies, which are essential for maintaining state across page requests.

Handling Forms: PHP is used to process form data sent via GET or POST methods, including validation and saving to a database.

Security: PHP includes built-in functions for security, like filtering input, protecting against SQL injection, and using prepared statements.

Frameworks: Tools like Laravel make PHP development even more efficient by offering features like routing, middleware, and ORM (Eloquent).

Review Outcome: This user story was successfully completed. PHP's role in web development was clearly understood, including its ability to create dynamic pages, interact with databases, and manage sessions.

`<?php

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $name = $_POST['name'];
    $email = $_POST['email'];

    if (empty($name) || empty($email)) {
        echo "Tên và email là bắt buộc!";
    } else {
        echo "Chào " . $name . "! Email của bạn là: " . $email;
    }
}
?>

<!-- Form HTML -->
<form method="post" action="<?php echo $_SERVER['PHP_SELF'];?>">
    Tên: <input type="text" name="name"><br>
    Email: <input type="text" name="email"><br>
    <input type="submit">
</form>`

***
[text](url) Shrint Meeting 3: ‹ Module & Revien>
Hệ thống quản lý cá nhân

đối tượng: bệnh nhân Bác sĩ Hệ thống blockchain Quản trị viên

***
[text](url)Route
Route Introduction
Điều khiển / định tuyến bộ điều khiển (Contreller) thực hiện gửi dữ liệu ( Model) ra bộ hiển thị (view)
[text](url)Khái niệm:
Controller là nơi xử lý logic giữa Route và View (hoặc Model).
Nhận request từ người dùng → xử lý → trả về response (HTML, JSON…).
Theo chuẩn OOP, Controller nên gọn, chia nhỏ logic ra các lớp Service nếu cần.
[text](url)Luồng cơ bản:
Route → Controller → Model → View

#Minh họa controller đặc sắc:

Chức năng: Bệnh nhân cấp quyền truy cập hồ sơ y tế cho bác sĩ


`namespace App\Http\Controllers;

use App\Models\MedicalRecord;
use App\Models\Permission;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;

class PermissionController extends Controller
{
    public function grantAccess(Request $request)
    {
        $request->validate([
            'record_id' => 'required|exists:medical_records,id',
            'doctor_id' => 'required|exists:users,id',
        ]);

        // Kiểm tra xem hồ sơ này có thuộc về bệnh nhân đang đăng nhập không
        $record = MedicalRecord::where('id', $request->record_id)
                               ->where('user_id', Auth::id())
                               ->firstOrFail();

        // Tạo quyền truy cập mới
        Permission::create([
            'medical_record_id' => $record->id,
            'user_id'           => $request->doctor_id,
            'permission_level'  => 'read', // có thể mở rộng thành 'write', 'full',...
            'granted_at'        => now(),
        ]);

        return redirect()->back()->with('success', 'Đã cấp quyền cho bác sĩ.');
    }
}`
* User Story 6 : View
Khái niệm
View là phần giao diện người dùng — nơi hiển thị dữ liệu đã xử lý từ controller.

Trong Laravel, view được viết bằng Blade Template (có cú pháp mở rộng từ HTML + PHP).

Cấu trúc thư mục
/resources/views/ Ví dụ: resources/views/medical/index.blade.php

Hiển thị dữ liệu từ controller
Ví dụ controller: