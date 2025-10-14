# 📘 Bài học : PHP và Laravel

# User Story 1:

* The goal was to understand the foundational syntax of PHP and its usage in writing dynamic and efficient PHP code.

Key Points Covered:

* PHP Tags: PHP code is enclosed within tags, and = ?> for short echo syntax.

* Variables: Variables in PHP begin with the $ symbol, followed by the variable name.

* Statements & Semicolons: PHP statements end with semicolons (;), signaling the end of an instruction.

* Data Types: PHP supports a variety of data types, including strings, integers, booleans, arrays, and objects.

* Control Structures: If-else, loops (for, while, foreach), and switch statements were also discussed.

* Functions: Functions are defined using the function keyword followed by a name and parentheses for parameters.

`<?php
$say = "hello";
`

Example:

```
<?php

 namespace App\Http\Controllers;

 use Illuminate\Http\Request;

 class testController extends Controller

{
    public function index(){

        $hang = "Hang say Hello";
        echo $hang;
    return view('testView');
    }
}
```


* Review Outcome: The user story was successfully completed. All the key elements of PHP syntax were clearly understood, including variables, operators, loops, and control structures. php Syntax

***

# User Story 2:

php programming Control The goal of this user story was to explore how PHP manages program flow, including loops, conditional statements, and function control.

Key Points Covered:

If Statements: Used to execute code based on conditions.

Switch Case: A control structure that allows multi-way branching.

Loops: Loops like for, while, and foreach were explored to execute repetitive tasks.

Break & Continue: These keywords allow control over the flow of loops, with break exiting the loop and continue skipping to the next iteration.

Function Calls: Functions were discussed as a method for breaking up code into reusable pieces, with the return statement used to output values.

Review Outcome: The task was completed successfully. All concepts related to control structures in PHP were covered effectively, and understanding of how to manage control flow in PHP was demonstrated.


```
<?php

$age = 20;

if ($age >= 18) {
    echo "Bạn đủ tuổi trưởng thành!";
} else {
    echo "Bạn chưa đủ tuổi trưởng thành.";
}
?>
```

***
# User Story 3:

Methods This user story focused on understanding PHP methods, which are essential for structuring and organizing code, particularly in object-oriented programming.

Key Points Covered:

Defining Methods: Methods are functions defined inside classes in PHP and are used to define behaviors for objects.

Public, Private, and Protected Methods: PHP supports different access modifiers for methods, allowing for the restriction or exposure of functionality.

Static Methods: Methods that belong to the class itself, rather than to instances of the class.

Constructor and Destructor: Special methods for initializing and cleaning up objects (__construct, __destruct).

_ Calling Methods: Methods are invoked using the object or the class name, depending on whether they are instance or static methods.

Review Outcome: This user story was completed successfully. The concept of methods, including access modifiers and static methods, was well understood.

```
<?php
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
?>
```


***

# User Story 4:

Php in Web App Development This user story emphasized the role of PHP in the broader context of web application development.

Key Points Covered:

Dynamic Content Generation: PHP is widely used to generate dynamic web pages by embedding PHP code within HTML.


Database Interaction: PHP works seamlessly with MySQL (or other databases) for CRUD operations (Create, Read, Update, Delete).


Sessions and Cookies: PHP handles user sessions and cookies, which are essential for maintaining state across page requests.


Handling Forms: PHP is used to process form data sent via GET or POST methods, including validation and saving to a database.


Security: PHP includes built-in functions for security, like filtering input, protecting against SQL injection, and using prepared statements.

Frameworks: Tools like Laravel make PHP development even more efficient by offering features like routing, middleware, and ORM (Eloquent).

Review Outcome: This user story was successfully completed. PHP's role in web development was clearly understood, including its ability to create dynamic pages, interact with databases, and manage sessions.


```
<?php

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
</form>
```

***
# Shrint Meeting 3: ‹ Module & Revien>

Hệ thống quản lý cá nhân

đối tượng: bệnh nhân Bác sĩ Hệ thống blockchain Quản trị viên

***
# User Strong 5: Route
## Route Introduction
* Điều khiển / định tuyến bộ điều khiển (Contreller) thực hiện gửi dữ liệu ( Model) ra bộ hiển thị (view)
# Khái niệm:
* Controller là nơi xử lý logic giữa Route và View (hoặc Model).
* Nhận request từ người dùng → xử lý → trả về response (HTML, JSON…).
* Theo chuẩn OOP, Controller nên gọn, chia nhỏ logic ra các lớp Service nếu cần.
# Luồng cơ bản:
Route → Controller → Model → View

#Minh họa controller đặc sắc:

Chức năng: Bệnh nhân cấp quyền truy cập hồ sơ y tế cho bác sĩ


```
namespace App\Http\Controllers;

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
}
```
***
#  User Story 6 : View
1. Khái niệm
* View là phần giao diện người dùng — nơi hiển thị dữ liệu đã xử lý từ controller.

Trong Laravel, view được viết bằng Blade Template (có cú pháp mở rộng từ HTML + PHP).

2.Cấu trúc thư mục
/resources/views/ 
Ví dụ: resources/views/medical/index.blade.php

3.Hiển thị dữ liệu từ controller
Ví dụ controller:
```
return view('medical.index', ['records' => $records]);
```
View nhận được biến $records và hiển thị:
```
<h1>Hồ sơ y tế của bạn</h1>

@foreach($records as $record)
    <div>
        <p>Ngày tạo: {{ $record->created_at }}</p>
        <p>Hash IPFS: {{ $record->ipfs_hash }}</p>
    </div>
@endforeach
```
4.Tái sử dụng layout
Laravel hỗ trợ layout (master page):
```
<!-- layout.blade.php -->
<html>
  <body>
    <header>@yield('header')</header>
    <main>@yield('content')</main>
  </body>
</html>
<!-- index.blade.php -->
@extends('layout')

@section('header')
    <h2>Xin chào, {{ Auth::user()->name }}</h2>
@endsection

@section('content')
    <p>Danh sách hồ sơ y tế</p>
    <!-- Hiển thị hồ sơ -->
@endsection
```
5.Giao tiếp Ajax (nâng cao)
Kết hợp Vue.js hoặc jQuery để làm view động hơn (hiện đại hơn):

```
<button onclick="loadData()">Xem hồ sơ</button>
<div id="result"></div>

<script>
function loadData() {
    fetch('/api/medical-records')
        .then(res => res.json())
        .then(data => {
            document.getElementById('result').innerText = JSON.stringify(data);
        });
}
</script>
```
6.Form gửi dữ liệu (POST):
```
<form method="POST" action="{{ route('medical.store') }}">
    @csrf
    <label>IPFS Hash:</label>
    <input name="ipfs_hash" />
    <button type="submit">Lưu</button>
</form>
```

***

# User Story 8: Model ( database )

In software design, a Model refers to the data structure that represents the data you are working with in your application. It's a blueprint of the data entities that your application will interact with, and it usually maps to a table in a database (in a relational database). The Model encapsulates the business logic and data validation associated with the data.

Example for your health system: A Patient model could represent a person who has health data, with attributes such as patient_id, name, birth_date, medical_history, etc.
Model (Patient Model)


```
<php?
from flask_sqlalchemy import SQLAlchemy
from datetime import datetime
    # Khởi tạo đối tượng SQLAlchemy
db = SQLAlchemy()

class Patient(db.Model):
    __tablename__ = 'patients'  # Tên bảng trong cơ sở dữ liệu
    
    # Các cột trong bảng patients
    patient_id = db.Column(db.Integer, primary_key=True)  # Khoá chính
    name = db.Column(db.String(100), nullable=False)  # Tên bệnh nhân
    birth_date = db.Column(db.Date, nullable=False)  # Ngày sinh
    medical_history = db.Column(db.Text, nullable=True)  # Tiền sử bệnh lý (có thể null)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)  # Thời gian tạo bản ghi
    
    # Phương thức hiển thị chuỗi đại diện
    def __repr__(self):
        return f"<Patient {[self.name](http://self.name/)}>"
    
    # Phương thức khởi tạo (Constructor)
    def __init__(self, name, birth_date, medical_history=None):
        [self.name](http://self.name/) = name
        self.birth_date = birth_date
        self.medical_history = medical_history
```


***

# User Story 9: ORM

ORM is a programming technique that allows developers to interact with a relational database using object-oriented programming (OOP) principles. Instead of writing raw SQL queries, developers can work with Python classes and objects, and the ORM library will handle the conversion to SQL under the hood.

Popular ORM libraries: In Python, SQLAlchemy is a commonly used ORM tool for managing database interactions.

Example for your system: When working with a Patient model, instead of writing SQL queries like SELECT * FROM patients, you can use the ORM to work with objects like patient.query.all().
class ( Model)- Table (Database) Mapping
[text](url)CODE:

`php artisan key : generate
php artisan migrate
php artisan db: seed `

1.Patient Model
`php artisan key: generate`
2.patient_table
* up
* down
`php artisan make:migration create_patients_table`
3.cho dữ liệu vào trong DatabaseSeeder tiếp đến
`php artisan db:seed `

# User Story 10: CRUD

CRUD operations are the basic functions for interacting with data in a database:

Create: Insert new records into the database.

Read: Retrieve records from the database.

Update: Modify existing records in the database.

Delete: Remove records from the database.

In the context of your health management system, CRUD operations would handle tasks like adding new patients, viewing patient data, updating records, and deleting old data (e.g., when a patient's record is no longer needed).

Example Code for a Health Management System using ORM (SQLAlchemy) Let’s say you’re using Flask for the backend and SQLAlchemy as the ORM. Here's an example of how you might structure the code for the Patient model and CRUD operations. CRUD Operations (Using ORM)
Create

```
def create_patient(name, birth_date, medical_history=None):
    new_patient = Patient(name=name, birth_date=birth_date, medical_history=medical_history)
    db.session.add(new_patient)
    db.session.commit()
    return new_patient`
Read (Retrieve All Patients)

`def get_all_patients():
    return Patient.query.all()
Read (Retrieve a Single Patient by ID)
def get_patient_by_id(patient_id):
    return Patient.query.get(patient_id)
```


Update (Modify Patient Data):

```
def update_patient(patient_id, name=None, birth_date=None, medical_history=None):
    patient = Patient.query.get(patient_id)
    if patient:
        if name:
            [patient.name](http://patient.name/) = name
        if birth_date:
            patient.birth_date = birth_date
        if medical_history:
            patient.medical_history = medical_history
        db.session.commit()
    return patient
```


Delete (Remove a Patient):

```
def delete_patient(patient_id):
    patient = Patient.query.get(patient_id)
    if patient:
        db.session.delete(patient)
        db.session.commit()
    return patient
```

