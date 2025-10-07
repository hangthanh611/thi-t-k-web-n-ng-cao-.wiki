# user story 14: Phát triển Resfful API trong Laravel
* Miêu tả (What is it?):phát triển một RESTful API trong Laravel để quản lý dữ liệu sản phẩm (Products).

API này cho phép client (web hoặc mobile) tương tác với cơ sở dữ liệu thông qua các thao tác cơ bản:
GET: Lấy danh sách hoặc chi tiết sản phẩm.
POST: Tạo sản phẩm mới.
PUT/PATCH: Cập nhật sản phẩm.
DELETE: Xóa sản phẩm.
API tuân theo nguyên tắc REST, trả về dữ liệu ở định dạng JSON và sử dụng HTTP Status Code để thông báo kết quả.

* Code:

`php artisan make:model Product -m
`

* Demo(Screenshot):