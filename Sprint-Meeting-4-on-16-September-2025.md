# User story 7:Module 2

# Xây dựng ứng dụng Web với Laravel
# 2.4: Database
Trong Laravel, Model là một lớp (class) dùng để tương tác với bảng dữ liệu trong cơ sở dữ liệu (database). Mỗi model thường ánh xạ tới một bảng trong database, giúp lập trình viên:

Thực hiện các truy vấn (SELECT, INSERT, UPDATE, DELETE) một cách dễ dàng mà không cần viết SQL thủ công.
Quản lý quan hệ giữa các bảng (ví dụ: one-to-many, many-to-many, belongsTo...).
Định nghĩa các quy ước đặc biệt như: tên bảng, khóa chính, timestamp.
Tách biệt rõ ràng giữa business logic và cấu trúc dữ liệu, giúp mã nguồn dễ bảo trì.
# Quy ước trong chương trình
Tên bảng: số nhiều, viết hoa đầu (Users, Tours, Categories).
Khóa chính: Không dùng id mặc định, dùng userID, tourID, v.v.
Khai báo trong model:
```
protected $table = 'Users';
protected $primaryKey = 'userID';
```
# Quy ước trong chương trình
Mỗi bảng trong database tương ứng với 1 Model.
Tên Model viết số ít, chữ đầu viết hoa (ví dụ: Flower, Category, User, Order).
Mối quan hệ giữa các bảng được định nghĩa bằng các hàm trong Model (hasMany, belongsTo, v.v.).
# Các bảng chính

1.Users – thông tin người dùng

2.Categories – loại hoa (hoa sinh nhật, hoa cưới, hoa tang lễ, …)

3.Flowers – thông tin từng loại hoa (tên, giá, mô tả, ảnh, loại)

4.Orders – đơn đặt hoa của khách hàng

# User story 8
# 2.4.1: Migration
Migration trong Laravel là cơ chế định nghĩa và thay đổi cấu trúc database bằng code PHP, thay vì SQL thủ công. Giống "version control" cho database.
# Lệnh Migration thường dùng
* php artisan make:migration create_users_table → tạo migration mới.
* php artisan migrate → chạy migrations chưa thực hiện.
* php artisan migrate:rollback → quay lại migration gần nhất.
* php artisan migrate:fresh → xóa DB và migrate lại.
# Code Migration trong chương trình
```
# Code Migration trong chương trình
# Migration Users
```Schema::create('users', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('email')->unique();
    $table->string('password');
    $table->timestamps();
});
```
# Migration Categories
```Schema::create('categories', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->timestamps();
});
```
# Migration Flowers
```Bạn:
	Schema::create('flowers', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->text('description')->nullable();
    $table->decimal('price', 10, 2);
    $table->string('image')->nullable();
    $table->foreignId('category_id')->constrained('categories')->onDelete('cascade');
    $table->timestamps();
});
```
# Migration Orders
```
Schema::create('orders', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained('users')->onDelete('cascade');
    $table->foreignId('flower_id')->constrained('flowers')->onDelete('cascade');
    $table->integer('quantity');
    $table->decimal('total_price', 10, 2);
    $table->timestamps();
});
```
# User story 9
# 2.4.2: Eloquent ORM
Eloquent ORM là hệ thống ORM tích hợp Laravel, cung cấp Active Record pattern để tương tác database qua code PHP hướng đối tượng.
# Đặc điểm chính
* Mapping model ↔ bảng.
* Quan hệ: hasOne, hasMany, belongsTo, belongsToMany.
* Accessors/Mutators xử lý dữ liệu.
* Truy vấn fluent, expressive.
# Các Model và hàm trong chương trình
# User Model
```class User extends Model
{
    use HasFactory;

    protected $fillable = ['name', 'email', 'password'];

    public function orders()
    {
        return $this->hasMany(Order::class);
    }
}
```
# Category Model
```class Category extends Model
{
    use HasFactory;

    protected $fillable = ['name'];

    public function flowers()
    {
        return $this->hasMany(Flower::class);
    }
}
```
# flower Model
```class Flower extends Model
{
    use HasFactory;

    protected $fillable = ['name', 'description', 'price', 'image', 'category_id'];

    public function category()
    {
        return $this->belongsTo(Category::class);
    }

    public function orders()
    {
        return $this->hasMany(Order::class);
    }
}
```
# Order Model
```class Order extends Model
{
    use HasFactory;

    protected $fillable = ['user_id', 'flower_id', 'quantity', 'total_price'];

    public function user()
    {
        return $this->belongsTo(User::class);
    }

    public function flower()
    {
        return $this->belongsTo(Flower::class);
    }
}
```
# Các truy vấn Eloquent thường dùng
1.Eager Loading (nạp trước quan hệ)
```$flowers = Flower::with('category')->get();```
2.Query Builder
```$expensive = Flower::where('price', '>', 500000)->orderBy('price', 'desc')->get();```
3.Mutators & Accessors
```public function getPriceAttribute($value)
{
    return number_format($value, 0, ',', '.') . ' VND';
}
```
4.Quan hệ & Eager Loading Constraints
```$orders = Order::with(['user', 'flower.category'])->get();```
5.Pagination
```$flowers = Flower::paginate(10);```

6.Scopes (Query Scopes)

```public function scopePopular($query)
{
    return $query->where('price', '>', 300000);
}
```
	
→ Gọi trong controller:

```$popularFlowers = Flower::popular()->get();```
