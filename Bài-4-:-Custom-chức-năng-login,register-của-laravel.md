- Tạo project laravel
- Chạy *php artisan make:auth*
- *Database/migration/create_users_table.php* thêm vào funtion up() dòng sau

        $table->string('role');

- Chạy *php artisan migrate*
- *app/User.php* sửa lại như sau 

        protected $fillable = [
            'name', 'email', 'password','role'
        ];

- *app/http/auth/registerController.php* sửa lại như sau
 + thêm đoạn code sau vào validater()

        'role' => 'required|string|max:255',
 
 + thêm đoạn code sau vào create()

        'role' => $data['role'],

- *resource/view/auth/register.blade.php* thêm code sau dưới code hiển thị textbox của password

        <div class="form-group row">
            <label for="role" class="col-md-4 col-form-label text-md-right">Role</label>
            <div class="col-md-6">
                <input id="role" type="text" class="form-control" name="role" required>
            </div>
        </div>

- *resource/view/home.blade.php* sửa đoạn text *You are logged in!* thành đoạn sau

        Bạn đang đăng nhập với quyền {{ Auth::user()->role }} !

- Thực hiện đăng kí và login để xem kết quả

***Các bạn có thể tùy biến nhiều kiểu khác tùy tính chất project. Hiện tại code bên trên mới là đăng kí trong admin vậy nếu các bạn có chức năng login của thành viên ngoài site chính thì sao. Dưới đây mình sẽ hướng dẫn làm mutiAuth***

### Tài liệu tham khảo 

- [link 1](https://medium.com/@shuvosutradhar/laravel-5-6-multi-auth-d6641dd2d6e2)
