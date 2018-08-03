- Ở đây mình đề cập đến các hàm dùng sẵn trong laravel như array,route,... điển hình là cái hay dùng là *dd()*
- Tất cả chúng đều [ở đây](https://laravel.com/docs/5.6/helpers)
- Sau đây mình sẽ hướng dẫn các bạn tự tạo những hàm như thế. Trước hết mình sẽ hướng dẫn các bạn làm 1 cái như Facades DB
 + tạo thư mục Helper trong app
 + tạo 1 file tên là start.php
 + chạy php artisan make:auth với php artisan migrate để sử dụng login
 + Trong file start.php có đoạn code sau 

        <?php
        namespace App\Helper;
        class start
        {
	        public static function String($string)
	        {
		      return $string;
	        }
        }

 + chúng ta sẽ tạo service provider trong cấu hình Laravel và tạo một bí danh để sử dụng helper bằng lệnh sau *php artisan make:provider helperServiceProvider*
 + truy cập *app/Providers* mở file vừa tạo. Trong function *register()* hãy thêm đoạn code sau

        public function register()
        {
            require_once app_path() . '/helper/start.php';
        }

 + Tiếp theo, chúng ta cần thông báo cho Laravel về service provider của chúng ta để nó có thể nạp nó trong quá trình khởi động. Hãy mở config/app.php và thêm các mục sau đây vào cuối mảng providers

        App\Providers\StartServiceProvider::class,

 + Để sử dụng helper của chúng ta theo một cách thuận tiện, chúng ta cũng có thể tạo ra một bí danh. Vì vậy, chúng ta hãy làm điều đó bằng cách thêm mục sau đây vào cuối mảng aliases trong cùng một tập tin

        'Start' => App\Helpers\start::class,

 + Sau đó các bạn vào HomeController thêm thư viện *use App\helper\start;*. Tại function home() thì sửa lại như sau 

        public function index()
        {
            $string  = Start::String('xin chào');
            return view('home',['str'=>$string]);
        }

 + Sau đó vào home.blade.php và thêm đoạn *{{ $str }}* vào đâu đó để hiển thị nó ra.Vậy là đã hoàn tất rồi đó
- [link tham khảo](https://code.tutsplus.com/vi/tutorials/how-to-create-a-laravel-helper--cms-28537)
- Bên trên là 1 kiểu như Facades DB. Bây giờ mình sẽ hướng dẫn làm kiểu như hàm dd() mà bạn có thể gọi ở bất kì đâu
 + trong *app/helper* tạo file *finish.php* với nội dung sau 

        <?php
 
        if(function_exists('Integer'))
        {
	    function Integer($int = 1)
	    {
		return $int;
	    }
        }

 + trong composer.json  thêm đoạn code để autoload cái file  vừa tạo  ở *autoload*

        "autoload": {
            "files":[
                "app/helper/finish.php"
            ],
            "classmap": [
                "database/seeds",
                "database/factories"
            ],
            "psr-4": {
                "App\\": "app/"
            }
        },

 + Sau đó chạy lệnh composer dump-autoload . check xem trong vendor/composer/autoload_files.php đã có cái file mà mình mới thêm vào autoload chưa. nó sẽ ntn 

        '58bf0df2896fa5308c6c4607961f0aed' => $baseDir . '/app/helper/finish.php', 
 
 + Vào home.blade.php viết thêm đoạn hiển thị sau vào đâu đó {{ Integer(3) }}. thế là thành công dồi đó
