# User story 10:Module 2
# Xây dựng ứng dụng web với laravel
# user story 11
# 2.5: CRUD
CRUD là viết tắt của:
* Create: Thêm mới dữ liệu
* Read: Xem danh sách / chi tiết
* Update: Cập nhật thông tin
* Delete: Xóa dữ liệu
Mục tiêu:
Xây dựng chức năng CRUD cho bảng Flowers (hoa) trong hệ thống bán hoa.
# Lý thuyết
Laravel hỗ trợ CRUD thông qua:
* Model (đại diện cho bảng)
* Controller (xử lý logic)
* View (Blade) (giao diện hiển thị)
* Route (đường dẫn truy cập)
 Lệnh tạo nhanh Controller có sẵn CRUD:
```php artisan make:controller FlowerController --resource```
Chi tiết kỹ thuật trong chương trình
# Create (Thêm mới):
```<form action="{{ route('flowers.store') }}" method="POST" enctype="multipart/form-data">
  @csrf
  <input type="text" name="name" placeholder="Tên hoa">
  <input type="text" name="price" placeholder="Giá">
  <textarea name="description" placeholder="Mô tả"></textarea>
  <input type="file" name="image">
  <select name="category_id">
    @foreach($categories as $category)
      <option value="{{ $category->id }}">{{ $category->name }}</option>
    @endforeach
  </select>
  <button type="submit">Thêm hoa</button>
</form>
```
# Controller xử lý:
```public function store(Request $request)
{
    $data = $request->validate([
        'name' => 'required',
        'price' => 'required|numeric',
        'description' => 'nullable',
        'category_id' => 'required|exists:categories,id',
        'image' => 'nullable|image|max:2048'
    ]);

    if ($request->hasFile('image')) {
        $data['image'] = $request->file('image')->store('flowers', 'public');
    }

    Flower::create($data);

    return redirect()->route('flowers.index')->with('success', 'Thêm hoa thành công!');
}
```
# Read
```public function index()
{
    $flowers = Flower::with('category')->paginate(10);
    return view('flowers.index', compact('flowers'));
}
```
# View
```@foreach($flowers as $flower)
  <tr>
    <td>{{ $flower->name }}</td>
    <td>{{ $flower->price }}</td>
    <td>{{ $flower->category->name }}</td>
    <td>
      <a href="{{ route('flowers.edit', $flower->id) }}">Sửa</a>
      <form action="{{ route('flowers.destroy', $flower->id) }}" method="POST">
        @csrf @method('DELETE')
        <button>Xóa</button>
      </form>
    </td>
  </tr>
@endforeach
```
# Update
```public function edit($id)
{
    $flower = Flower::findOrFail($id);
    $categories = Category::all();
    return view('flowers.edit', compact('flower', 'categories'));
}

public function update(Request $request, $id)
{
    $flower = Flower::findOrFail($id);
    $data = $request->validate([
        'name' => 'required',
        'price' => 'required|numeric',
        'category_id' => 'required|exists:categories,id',
        'image' => 'nullable|image|max:2048'
    ]);

    if ($request->hasFile('image')) {
        $data['image'] = $request->file('image')->store('flowers', 'public');
    }

    $flower->update($data);

    return redirect()->route('flowers.index')->with('success', 'Cập nhật hoa thành công!');
}
```
# Delete
public function destroy($id)
{
    $flower = Flower::findOrFail($id);
    $flower->delete();
    return redirect()->route('flowers.index')->with('success', 'Xóa hoa thành công!');
}
# User story 12
# 2.6: Authentication
Authentication trong WebBookingTravel chia thành 2 guards: 'web' cho client (khách hàng) và 'admin' cho quản trị. Sử dụng logic custom, không dùng Laravel Breeze, với login/logout thủ công và validation qua service.

Trong Shop Bán Hoa có hai loại tài khoản:
Khách hàng (Client) – mua hàng, đặt đơn
Quản trị viên (Admin) – quản lý sản phẩm, danh mục, đơn hàng
# Lý thuyết
Laravel dùng Guards và Providers để định nghĩa các loại người dùng:
web: cho người dùng thông thường
admin: cho người quản trị

Laravel hỗ trợ sẵn qua Auth facade:
```Auth::attempt(['email' => $email, 'password' => $password]);
Auth::logout();
Auth::user();
```
# Chi tiết kỹ thuật trong chương trình
# Guards Setup (config/auth.php)
```'guards' => [
    'web' => [
        'driver' => 'session',
        'provider' => 'users',
    ],

    'admin' => [
        'driver' => 'session',
        'provider' => 'admins',
    ],
],

'providers' => [
    'users' => [
        'driver' => 'eloquent',
        'model' => App\Models\User::class,
    ],

    'admins' => [
        'driver' => 'eloquent',
        'model' => App\Models\Admin::class,
    ],
],
```
# Client Authentication (Guard “web”)

LoginController (khách hàng)
```public function login(Request $request)
{
    $credentials = $request->only('email', 'password');
    if (Auth::guard('web')->attempt($credentials)) {
        return redirect()->route('home')->with('success', 'Đăng nhập thành công!');
    }
    return back()->withErrors(['email' => 'Sai thông tin đăng nhập']);
}
```
# Admin Authentication (Guard “admin”)

AdminLoginController:
```public function login(Request $request)
{
    $credentials = $request->only('email', 'password');
    if (Auth::guard('admin')->attempt($credentials)) {
        return redirect()->route('admin.dashboard');
    }
    return back()->withErrors(['email' => 'Sai thông tin đăng nhập quản trị']);
}
```
# AdminValidationService

Một service kiểm tra quyền quản trị:
```class AdminValidationService
{
    public static function check()
    {
        if (!Auth::guard('admin')->check()) {
            abort(403, 'Bạn không có quyền truy cập!');
        }
    }
}
```
# Bảo mật
Dùng middleware auth và auth:admin
Mã hóa mật khẩu bằng bcrypt() khi đăng ký
```User::create([
    'name' => $request->name,
    'email' => $request->email,
    'password' => bcrypt($request->password),
]);
```
# 2.7: Blade template