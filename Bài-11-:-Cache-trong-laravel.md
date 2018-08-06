## Cấu hình 

- File cấu hình là *config/cache.php* 
- Bạn có thể lựa chọn apc,array,database,file,memcached,redis để lưu trữ cache. Ở đây mình sẽ sử dụng database.Các bạn sẽ sửa lại thành như thế này 

        'default' => env('CACHE_DRIVER', 'database'),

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

## Demo

- tạo project laravel ,tạo csdl , chạy auth , đăng kí 1 tài khoản admin
- Trong route/web.php thêm như sau để test 

        Event::listen('illuminate.query',function($query){
            var_dump($query);
        });
        //route 1
        Route::get('/tableUser',function(){
	      return Cache::rememberForever('User',function(){
                 return DB::table('users')->get();
              });
        });
        //route 2
        Route::get('/User',function(){
	      return Cache::get('User','chưa có gì trong cache');
        });

- Chạy cái route 2 trước. Sau đó chạy route 1 . Cuối cùng chạy lại route 2
