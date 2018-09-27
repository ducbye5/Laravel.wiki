- Form validate là bước validate dữ liệu ở phía server để tránh trường hợp dữ liệu dưới client bị hack qua validate(sửa code validate dưới client)
- tạo file request *php artisan make:request FormRequest*
- mở file vừa tạo tại *app/http/requests* bạn sẽ thấy 3 function là rules*(),authorize(),message()
  - rules() là nơi bạn sẽ khai báo những validation ví dụ

        return [
           'username' => 'required|string|max:255',
           'password' => 'required|string|max:255',
        ];
  - authorize() là nơi bạn sẽ xác thực hay thực hiện 1 vài tác vụ. ví dụ như kiếm tra xem dữ liệu chỉnh sửa comment có phải do chính user đó viết ra sửa ko hay do 1 user khác.Trong trường hợp ko làm gì thì cứ *return true;* còn return là false thì một HTTP response với status 403 sẽ được tự động trả về và controller method của bạn sẽ không được thực hiện. ví dụ

        public function authorize()
        {
           $commentId = $this->route('comment');
           return Comment::where('id', $commentId)->where('user_id', Auth::id())->exists();
        }
- message() là thông báo được bắn ra khi thực hiện form validation. ví dụ

        public function messages()
         {
            return [
               'username.required' => Lang::get('username.is_required'),
               'password.required' => 'password ko được để trống',
            ];
         }
- Trong controller thì bạn chỉ cần khai báo sử dụng file request này và sử dụng như sử dụng request mặc định của laravel

      public function updateCorp(FormRequest $request){}

- Tài liệu tham khảo 

  + [link](https://viblo.asia/p/validation-trong-laravel-p1-Ljy5VxgVZra)

  + [link](https://laravel.com/docs/5.6/validation#available-validation-rules)

  + [create validation rule](https://viblo.asia/p/custom-validation-rule-laravel-55-bJzKmWoPl9N)