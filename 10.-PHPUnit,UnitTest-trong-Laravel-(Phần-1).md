### Cài đặt

1. Đầu tiên các bạn mở composer trong thư mục project laravel của các bạn và gõ lệnh sau `phpunit` hoặc `vendor/bin/phpunit` . Nếu composer hiện như sau **OK (2 tests, 2 assertions)** thì là các bạn đã thực hiện chạy được 2 chương trình trong 2 file test Example có trong laravel ở thư mục **tests**

2. Các bạn mở file phpunit.xml ở trong thư mục gốc của project. Các bạn sẽ thấy đoạn code sau : 

```
<testsuite name="Feature">
   <directory suffix="Test.php">./tests/Feature</directory>
</testsuite>
<testsuite name="Unit">
   <directory suffix="Test.php">./tests/Unit</directory>
</testsuite>
```
Giải thích 1 chút nhé : `<testsuite name="Feature">` đoạn code này để xác định folder đường dẫn để chạy các file mà các bạn sẽ viết code test. 2 folder *Feature* và *Unit* là có mặc định trong **tests** . `<directory suffix="Test.php">` là khai báo các file được sử dụng để test, `suffix="Test.php"` là khai báo những file có đuôi là *Test.php* . Ví dụ trong thư mục **Feature** các bạn tạo 3 file là *controllertest.php* ,  *viewtest.php* ,  *modelTest.php*  trong phpunit.xml bạn khai báo là `<directory suffix="Test.php">` thì chỉ có file *modelTest.php* được chạy để test thôi  hoặc bạn khai báo `<directory suffix="test.php">` thì 2 file *controllertest.php* ,  *viewtest.php* sẽ được chạy.

Có 1 tool hỗ trợ việc test bằng cách hiển thị thống kê các testcase đúng và chưa đúng ở các file test hiển thị trên trình duyệt dưới dạng HTML là Coverage. Tool này sẽ giúp ta biết được là đã chạy bao nhiêu testcase ở thư mục nào, đúng , sai hoặc chưa chạy bao nhiêu testcase. Để cài đặt các bạn làm những bước sau : 
* Các bạn down file Xdebug về máy và copy vào thư mục xampp/php/ext . [Tải Xdebug](https://xdebug.org/download.php)
* Các bạn vào file php.ini trên xampp ở apache thêm đoạn code sau vào cuối cùng : 
```
[XDebug]
zend_extension = "c:\xampp\php\ext\php_xdebug-2.5.5-7.1-vc14.dll"
;xdebug.remote_autostart = 1
;xdebug.profiler_append = 0
;xdebug.profiler_enable = 0
;xdebug.profiler_enable_trigger = 0
;xdebug.profiler_output_dir = "c:\xampp\tmp"
;xdebug.profiler_output_name = "cachegrind.out.%t-%s"
xdebug.remote_enable = 1
xdebug.remote_handler = "dbgp"
xdebug.remote_host = "127.0.0.1"
;xdebug.remote_log="c:\xampp\tmp\xdebug.txt"
xdebug.remote_port = 9000
;xdebug.trace_output_dir = "c:\xampp\tmp"
; 3600 (1 hour), 36000 = 10h
;xdebug.remote_cookie_expire_time = 36000
```

***zend_extension = "c:\xampp\php\ext\php_xdebug-2.5.5-7.1-vc14.dll"*** đây là đường dẫn tới file Xdebug mà các bạn down về và đặt nó trong xampp

* Cấu hình xong Xdebug các bạn vào composer và gõ đoạn lệnh sau để tạo thư mục chưa báo cáo `vendor\bin\phpunit --coverage-html app\Test\coverage` . Nếu hiện Load file Xdebug fail thì các bạn cần tải lại file Xdebug cho phù hợp với phiên bản php mà bạn dùng còn nếu chạy test bình thường thì là thành công
* Tạo coverage report : Truy cập phpunit.xml và thêm đoạn code sau 
```
    <filter>
        <whitelist processUncoveredFilesFromWhitelist="true">
            <directory suffix=".php">./tests/</directory>
        </whitelist>
    </filter>
    <logging>
        <log type="coverage-html" target="./tests/Coverage/" charset="UTF-8"/>
    </logging>
```
Sau đó chạy lênh sau trong composer `vendor/bin/phpunit --coverage-html coverage` nếu hiện ở cuối đoạn test là **Generating code coverage report in HTML format ... done** thì là thành công . Sau đó các bạn vào thư mục **tests/Converage** mở file *index.html* là thấy kết quả test đã được thống kê. Mỗi lần bạn chạy test thì kết quả sẽ được cập nhật

### Tài liệu tham khảo
* [Laravel](https://laravel.com/docs/5.6/testing)
* [Viblo](https://viblo.asia/p/php-unit-test-401-tao-bao-cao-coverage-reports-va-chi-so-crap-ByEZkWXWZQ0)
* [phpunit](https://phpunit.readthedocs.io/en/7.1/)


***Phần 1 tạm dừng ở việc cài cắm. Phần 2 mình sẽ hướng dẫn các bạn viết TestCase***




