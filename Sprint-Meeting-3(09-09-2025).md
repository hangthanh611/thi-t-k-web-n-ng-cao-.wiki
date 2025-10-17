# User story 4:Module 2
# Xây dựng ứng dụng Web với Laravel
# 2.1: Route
Route (định tuyến) là bảng hướng dẫn: mỗi (URL + HTTP METHOD) sẽ được chuyển tới đúng nơi xử lý. Bạn có thể hình dung nó giống quầy lễ tân trong một tòa nhà – nhận yêu cầu và chỉ bạn tới đúng phòng (controller). Nói ngắn gọn: (URL + METHOD) → (Controller / Closure).

Ví dụ đơn giản:
```
Route::get('/hello', function() { return 'Xin chào'; });
```
# Các điểm chính
* HTTP method: get (lấy dữ liệu), post (gửi form/tạo), put/patch (cập nhật), delete (xóa).
* Tham số động: {id} trong URL tự map vào tham số hàm.
* Named route: Gắn "nhãn" giúp gọi bằng route() thay vì viết chuỗi URL → dễ bảo trì.
* Middleware: Lớp lọc/bảo vệ chạy trước (auth, throttle...).
* Gom nhóm: prefix, name, middleware giúp tránh lặp khi có nhiều route cùng ngữ cảnh.
# User story 5
# 2.2: Controller
Controller là người điều phối: nhận request (từ route), gọi Model / Service để xử lý nghiệp vụ, sau đó trả về phản hồi (View / JSON / redirect). Mục tiêu: giữ route gọn, gom logic theo chủ đề và tạo điểm mở rộng sạch sẽ.
```
class ProductController extends Controller {
    public function index() { return view('products.index'); }
    public function show($id) { return Product::findOrFail($id); }
}
```
Khai báo route:

```
Route::get('/products', [ProductController::class,'index']);
Route::get('/products/{id}', [ProductController::class,'show']);
```
# Các điểm chính
* Gom nhóm logic theo resource (UserController, TourController...).
* Route chỉ điều hướng – không viết query/HTML tại route.
* Dependency Injection: Laravel tự cung cấp Request, service custom vào tham số hàm.
* Middleware cấp controller: đặt trong __construct() để áp dụng chung.
* Giữ mỗi action làm một việc rõ ràng (dễ test / đọc).
```
<?php

namespace App\Http\Controllers\Client; // Namespace cho controllers phía client

use App\Http\Controllers\Controller; // Import base Controller
use App\Models\Tour; // Model Tour
use App\Models\Category; // Model Category

class TourController extends Controller
{
    public function index() // Method hiển thị danh sách tours
    {
        $query = Tour::with('category')->where('status', 'published'); // Query tours đã publish, load category
        // Filtering logic for departure, type, category, keyword... // Logic lọc theo điểm khởi hành, loại tour, danh mục, từ khóa
        // ... (additional filtering code) // Code lọc bổ sung
        $tours = $query->orderByDesc('tourID')->paginate(12); // Sắp xếp theo ID giảm dần, phân trang 12 items
        $departures = Tour::where('status', 'published')->distinct()->pluck('departurePoint'); // Lấy danh sách điểm khởi hành duy nhất
        $filterCategories = Category::select('categoryID', 'categoryName')->get(); // Lấy danh sách categories cho bộ lọc
        $data = compact('tours', 'departures', 'filterCategories'); // Gom dữ liệu vào array
        return view('client.tours.tours', $data); // Trả về view với dữ liệu
    }
}
```
# User Story 6
# 2.3: View
View là tầng trình bày: nhận dữ liệu đã chuẩn hóa từ controller rồi tạo HTML cho trình duyệt. View không nên tự truy vấn DB hay chứa nghiệp vụ phức tạp – điều đó giúp thay đổi giao diện mà không ảnh hưởng logic.
```
<!-- resources/views/products/index.blade.php -->
<h1>Danh sách sản phẩm</h1>
<ul>
    @foreach($products as $p)
        <li>{{ $p->name }} - {{ number_format($p->price) }} VND</li>
    @endforeach
</ul>
```
# Các điểm chính
* Layout tái sử dụng: @extends() + @section().
* Escape mặc định: {{ }} an toàn XSS; {!! !!} chỉ khi tin tưởng nguồn.
* Tái sử dụng: @include, components cho các khối lặp.
* Phân trang: {{ $list->links() }} tạo sẵn HTML.
* Giảm logic: Chuẩn bị dữ liệu đầy đủ ở controller (ví dụ format số, gắn cờ trạng thái).
