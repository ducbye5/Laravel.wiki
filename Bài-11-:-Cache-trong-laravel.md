## Cấu hình 

- File cấu hình là *config/cache.php* 
- Bạn có thể lựa chọn apc,array,database,file,memcached,redis để lưu trữ cache. Ở đây mình sẽ sử dụng database.Các bạn sẽ sửa lại thành như thế này 

        'default' => env('CACHE_DRIVER', 'database'),

- Chạy lệnh *php artisan make:model Cache -m* để tạo model *Cache* và migration
- Sửa lại function up() như sau 

        public function up()
        {
            Schema::create('caches', function (Blueprint $table) {
                $table->string('key')->unique();
                $table->text('value');
                $table->integer('expiration');
            });
        }

- Chạy *php artisan migrate*

## Sử dụng

- Để sử dụng thì khai báo thư viện *use Cache;*
- Kiểm tra xem cache có tên là 'key' có tồn tại hay ko 
 + Cache::has('key')
- Tạo mới hoặc thêm dữ liệu vào cache 'key'
 + Cache::put('key',$value,$timeout) : 'key' là tên cache, $value là dữ liệu , $timeout là thời gian tồn tại của cache(phút)
 + Cache::add('key',$value,$timeout) : hàm này trả vè true nếu thành công , false thì ngược lại
 + Cache::forever('key',$value) : lưu vĩnh viễn
- Lấy dữ liệu từ cache 'key'
 + Cache::get('key',$default) : lấy dữ liệu cache có tên là 'key'.Trong trường hợp ko có cache đó thì sẽ trả về $default
 + Cache::remember('key',$timeout,function(){return 'oke';}) : lấy dữ liệu cache có tên là 'key'.Trong trường hợp ko có cache đó thì sẽ trả về giá trị từ function và lưu nó vào cache với tên là 'key' với thời gian tồn tại là $timeout
 + Cache::rememberForever('key',function(){return 'oke';}) : lấy dữ liệu cache có tên là 'key'.Trong trường hợp ko có cache đó thì sẽ trả về giá trị từ function và lưu nó vào cache với tên là 'key' và tồn tại vĩnh viễn
 + Cache::pull('key') : Lấy giá trị xong xóa luôn cache 'key'. Trong trường hợp ko tồn tại sẽ trả về null
- Xóa dữ liệu cache 'key'
 + Cache::forget('key')
 + Cache::flush() : hàm này sẽ xóa toàn bộ hệ thông cache
- Sử dụng function cache()
 + $value = cache(['key' => 'value'], $timeout);
-Cache tags
 + tạo : Cache::tags(['people', 'artists'])->put('John', $john, $timeout);
 + lấy dữ liệu : Cache::tags(['people', 'artists'])->get('John', $john, $timeout);
 + xóa : Cache::tags(['people', 'artists'])->flush(); xóa cache có cả 2 tag hoặc 1 trong 2 tag
