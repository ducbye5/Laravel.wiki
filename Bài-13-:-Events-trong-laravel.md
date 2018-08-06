## Event & listener hoạt động như thế nào

- Được gọi sau khi thực hiện xong 1 tác vụ nào đó. Ví dụ admin delete 1 bài post của bạn thì sau khi họ xóa thì sẽ bắn 1 thông báo tới email của bạn.

## Tạo Event

- Đăng kí event và listener trong *app\Providers\EventServiceProvider*

        protected $listen = [
                'App\Events\backend\NewsEvent' => [
                    'App\Listeners\backend\CreateNoteAfterLogin',
                ],
        ];

- Một event có thể có nhiều listener vì vậy bạn có thể khai báo nhiều listener trong 1 event
- Chạy đoạn lệnh sau *php artisan event:generate*
- Mở file *NewsEvent.php* trong *app\Events\backend* và sửa lại contruct() như sau

        public function __construct($data)
        {
            $this->data = $data;
        }

- Mở file *CreateNoteAfterLogin.php* trong *App\Listeners\backend* khai báo thư viện *use File* và  sửa lại function handle() như sau

         public function handle(NewsEvent $event)
         {
            try
            {
                $array = $event->data;
                $filename = $array['title'].'.txt';
                $noti = $array['noti'];
                File::put($filename,$noti);
                return true;
            }catch(\Exception $e)
            {
                \Log::error($e->getMessage());
                return false;
            }
         }

- Trong HomeController thì khái báo sử dụng event *use Event;use App\Events\backend\NewsEvent;* và sửa lại function index() như sau

        public function index()
        {
            $data = ['title'=>'Noti','noti'=>'Đăng nhập thành công'];
            event(new NewsEvent($data));
            return view('home');
        }

- Đăng nhập và check trong public xem có file Noti.txt vừa được tạo  và nội dung trong đó là 'Đăng nhập thành công'. Bạn có thể tùy biến nhiều kiểu như gửi mail hay 1 tác vụ gì khác
- Nên đưa các xử lí của mình vào hàng đợi Queue. Ví dụ bạn gửi mail để thông báo thì quá trình gửi mail có thể sẽ mất thời gian vì vậy để ko khiến người dùng đợi gửi mail xong mới được thực hiện tác vụ khác thì nên cho các xử lí ở listener vào hàng đợi.

        use Illuminate\Contracts\Queue\ShouldQueue;
        class CreateNoteAfterLogin implements ShouldQueue
        {
           use InteractsWithQueue;
           //Do something
        }

- Cấu hình Queue bạn có thể xem thêm ở [Bài 14](https://github.com/ducbye5/Laravel/wiki/B%C3%A0i-14-:-Queue-trong-laravel)


## Tài liệu tham khảo

- [link 1](https://laravel.com/docs/5.6/events)
- [link 2](https://viblo.asia/p/event-trong-laravel-YWOZryYrKQ0)