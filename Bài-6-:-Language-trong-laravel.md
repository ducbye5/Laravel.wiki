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
- Code demo
 + tạo project mới, kết nối database và tạo đăng nhập sử dụng auth của laravel
 + tại *resource/view/lang/en* tạo 1 file *label.php* với nội dung sau

        <?php

          return [
           'laravel' => 'Laravel',
           'login' => 'Login',
           'register' => 'Register',
           'doc' => 'Documentation',
           'new' => 'News',
           'email' => 'E-Mail Address',
           'password' => 'Password',
           'remember_me' => 'Remember Me',
           'forgot_password' => 'Forgot Your Password?',
           'lang' => [
             'en' => 'English',
             'vi' => 'Tiếng Việt',
             'jp' => '日本語',
           ],
      ];

 + Tiếp tục tạo folder 'vi' trong *resource/view/lang* và file *label.php* trong folder 'vi' với nội dung như trên nhưng thay các giá trị value bằng tiếng việt

 + tạo middleware Locale với nội dung sau 

        <?php
        namespace App\Http\Middleware;

        use Closure;
        use Lang;
        use Session;
        class Locale
        {
           /**
           * Handle an incoming request.
           *
           * @param  \Illuminate\Http\Request  $request
           * @param  \Closure  $next
           * @return mixed
           */
           public function handle($request, Closure $next)
           {
              if (!Session::has('locale')) {
                Session::put('locale', config('app.locale'));
              }
              Lang::setLocale(Session::get('locale'));
              return $next($request);
           }
       }

 + *app/http/kernel.php*=> thêm đoạn code sau vào cuối *protected $routeMiddleware*

        'localization' => \App\Http\Middleware\Locale::class,

 + tạo controller *LangController* với nội dung sau

        <?php

        namespace App\Http\Controllers;

        use Illuminate\Http\Request;
        use Session;

        class LangController extends Controller
        {
            public function postLang(Request $request)
              {
                  Session::put('locale', $request->locale);
                  return redirect()->back();
              }
        }

 +  Trong *Routes/web.php* sửa lại thành

        Route::group(['middleware' => 'localization', 'prefix' => Session::get('locale')], function() {

           Auth::routes();

           Route::get('/home', 'HomeController@index')->name('home');

           Route::post('/lang', [
            'as' => 'switchLang',
            'uses' => 'LangController@postLang',
          ]);

          Route::get('/', function () {
            return view('welcome');
          });
        });

 + Trong *welcome.blade.php* sửa lại thành như sau 

       <div class="flex-center position-ref full-height">
          @if (Route::has('login'))
              <div class="top-right links">
                  <form action="{{ route('switchLang') }}" class="form-lang" method="post">
                      <select name="locale" onchange='this.form.submit();'>
                          <option value="en">{{ trans('label.lang.en') }}</option>
                          <option value="vi"{{ Lang::locale() === 'vi' ? 'selected' : '' }}>{{ trans('label.lang.vi') }}</option>
                          <option value="jp"{{ Lang::locale() === 'jp' ? 'selected' : '' }}>{{ trans('label.lang.jp') }}</option>
                      </select>
                      {{ csrf_field() }}
                  </form>
                  <a href="{{ url('/login') }}">{{ Lang::get('label.login') }}</a>
                  <a href="{{ url('/register') }}">{{ Lang::get('label.register') }}</a>
              </div>
          @endif

          <div class="content">
              <div class="title m-b-md">
                  {{ trans('label.laravel') }}
              </div>
              <div class="links">
                  <a href="https://laravel.com/docs">{{ __('label.doc') }}</a>
                  <a href="https://laravel-news.com">@lang('label.new')</a>
              </div>
          </div>
        </div>

- Mọi thứ đã xong chạy và test thử