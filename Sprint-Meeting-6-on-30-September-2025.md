# User Story 13: Module 3
# Tích hợp PHP với Laravel
# 3.1: Triển khai thư viện PHP trong laravel
Laravel hỗ trợ cài đặt thư viện PHP thông qua Composer – công cụ quản lý gói (package manager) phổ biến trong PHP.
Mỗi gói (package) đều được định nghĩa trong file composer.json.

```composer require vendor/package-name```

Ví dụ, trong Shop Bán Hoa, ta có thể dùng các thư viện:
* intervention/image: Xử lý, resize ảnh hoa
* barryvdh/laravel-dompdf: Xuất hóa đơn PDF
* nesbot/carbon: Xử lý ngày tháng đặt hàng

Ví dụ cài thư viện xử lý ảnh hoa:

```composer require intervention/image```

Cấu hình sử dụng:

```use Intervention\Image\Facades\Image;

public function upload(Request $request)
{
    $file = $request->file('image');
    $image = Image::make($file)->resize(300, 300);
    $image->save(public_path('images/'.$file->getClientOriginalName()));
}
```
# 3.2: An toàn session và bảo vệ CSRF
Mục tiêu:
Đảm bảo an toàn khi người dùng đăng nhập hoặc thực hiện các hành động có gửi form.

#  Session trong Laravel

Session dùng để lưu trữ thông tin đăng nhập, giỏ hàng, token bảo mật,…

```Session::put('user_id', $user->id);
Session::put('user_name', $user->name);
```
# Kiểm tra đăng nhập:
```if (Session::has('user_id')) {
    return view('home');
}
```
# Xóa session khi đăng xuất:

```Session::flush();```

CSRF (Cross-Site Request Forgery)

Laravel tự động bảo vệ form bằng CSRF Token, ngăn kẻ tấn công gửi request giả mạo.
Trong Blade form luôn thêm:

```<form method="POST" action="{{ route('flowers.store') }}">
    @csrf
    <!-- nội dung form -->
</form>
```
Ví dụ minh họa

Giả sử người dùng đang mua hoa và thêm vào giỏ hàng:

```public function addToCart(Request $request, $flowerId)
{
    $cart = Session::get('cart', []);
    $cart[] = $flowerId;
    Session::put('cart', $cart);
    return redirect()->route('cart')->with('success', 'Đã thêm hoa vào giỏ hàng!');
}
```

# 3.3: Kiểm tra dữ liệu người dùng trong laravel
Mục tiêu:Xác thực dữ liệu đầu vào (validation) để tránh lỗi hoặc tấn công injection.
# Lý thuyết
Laravel cung cấp hàm validate() trong controller để kiểm tra dữ liệu trước khi lưu vào database.
# Ví dụ khi thêm sản phẩm hoa mới:

```public function store(Request $request)
{
    $validated = $request->validate([
        'name' => 'required|string|max:255',
        'price' => 'required|numeric|min:10000',
        'description' => 'nullable|string',
        'category_id' => 'required|exists:categories,id',
        'image' => 'nullable|image|max:2048'
    ], [
        'name.required' => 'Tên hoa không được để trống',
        'price.numeric' => 'Giá phải là số',
        'category_id.exists' => 'Danh mục không hợp lệ'
    ]);

    Flower::create($validated);
    return redirect()->route('flowers.index')->with('success', 'Thêm hoa thành công!');
}
```
# Demo
![alt](url)<img width="1920" height="1080" alt="090fd1760e20d740601ef085e12ab3ee 2" src="https://github.com/user-attachments/assets/9cdf56e0-cc8c-402c-8d75-998a36d7d43a" />

