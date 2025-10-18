# User story 14:Module 3
# Tích hợp PHP và Laravel
# User story 14: Phát triển Resfful API trong Laravel
* Miêu tả (What is it?):phát triển một RESTful API trong Laravel để quản lý dữ liệu sản phẩm (Products).

API này cho phép client (web hoặc mobile) tương tác với cơ sở dữ liệu thông qua các thao tác cơ bản:
GET: Lấy danh sách hoặc chi tiết sản phẩm.
POST: Tạo sản phẩm mới.
PUT/PATCH: Cập nhật sản phẩm.
DELETE: Xóa sản phẩm.
API tuân theo nguyên tắc REST, trả về dữ liệu ở định dạng JSON và sử dụng HTTP Status Code để thông báo kết quả.

* Code:
Routes API

Tạo file routes/api.php (tự động có sẵn khi cài Laravel).
`php artisan make:model Product -m
`
```use Illuminate\Support\Facades\Route;
use App\Http\Controllers\Api\FlowerController;
use App\Http\Controllers\Api\CategoryController;

// Lấy danh sách hoa
Route::get('/flowers', [FlowerController::class, 'index']);

// Lấy chi tiết hoa theo ID
Route::get('/flowers/{id}', [FlowerController::class, 'show']);

// Lấy danh sách danh mục
Route::get('/categories', [CategoryController::class, 'index']);
```
# GET API để lấy danh sách hoa
```public function index()
{
    $flowers = Flower::all();
    return response()->json([
        'status' => true,
        'message' => 'Danh sách hoa',
        'data' => $flowers
    ]);
}
```
# GET API để lấy chi tiết hoa cụ thể
```public function show($id)
{
    $flower = Flower::find($id);
    if (!$flower) {
        return response()->json(['status' => false, 'message' => 'Không tìm thấy hoa']);
    }
    return response()->json([
        'status' => true,
        'data' => $flower
    ]);
}
```
# GET API để lấy danh mục hoa

```public function index()
{
    $categories = Category::all();
    return response()->json([
        'status' => true,
        'message' => 'Danh sách danh mục hoa',
        'data' => $categories
    ]);
}
```

# User Story 15:API Controller

1.Mô tả

* API Controller là nơi xử lý logic của API — tiếp nhận request, truy vấn dữ liệu và trả kết quả JSON.

Trong dự án Shop Bán Hoa, ta có:
* Api\FlowerController
* Api\CategoryController

2.Code

# Tạo controller

```
php artisan make:controller Api/FlowerController
php artisan make:controller Api/CategoryController

```

App/Http/Controllers/Api/FlowerController.php

```namespace App\Http\Controllers\Api;```

use App\Http\Controllers\Controller;
use App\Models\Flower;
use Illuminate\Http\Request;

```class FlowerController extends Controller
{
    public function index()
    {
        return response()->json(Flower::all());
    }

    public function show($id)
    {
        return response()->json(Flower::findOrFail($id));
    }
}
```

App/Http/Controllers/Api/CategoryController.php

```namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Category;

class CategoryController extends Controller
{
    public function index()
    {
        return response()->json(Category::all());
    }
}
```