- Bạn muốn hiển thị website của bạn theo nhiều ngôn ngữ khác nhau thì Language trong laravel sẽ hỗ trợ bạn làm điều đó.
- Trong thư mục resources/lang/en đã có file 'label.php' vì mặc định laravel là tiếng anh. Bạn có thể tùy chỉnh lại thành ngôn ngữ mong muốn. Ví dụ mình sẽ chuyển thành tiếng việt
 + tạo folder 'vi' và file 'label.php' trong file này các chúng ta sẽ return về 1 mảng gồm key và value bằng tiếng việt(copy từ file ở thư mục en và sửa lại value)
 + sửa lại default mặc định trong config/app.php và sửa 'locale' => 'en' thành 'locale' => 'vi'
 + Lang::setLocale('en') hoặc App::setLocale('vi') để thay đổi config trong app.php
==> để tùy biến lựa chọn ngôn ngữ thì bạn cần tạo 1 chức năng. Bạn có thể tham khảo [bài viết này](https://viblo.asia/p/da-ngon-ngulocalization-l10n-trong-ung-dung-web-voi-laravel-ZDEeLRrwvJb)
 + Các cách gọi ra dữ liệu : 
   + {{ __('label.doc') }}   
   + {{ Lang::get('label.doc') }}  
   + {{ trans('label.doc') }} 
   + @lang('label.doc')
