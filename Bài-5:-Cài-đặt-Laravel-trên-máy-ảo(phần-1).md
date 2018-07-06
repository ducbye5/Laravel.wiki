# Set up Laravel


Bước 1 : Cài đặt Vitualbox

[link down](https://www.virtualbox.org/wiki/Downloads)

Bước 2 : Tạo một phiên bản máy ảo trên virtualbox

[link hướng dẫn](http://vforum.vn/diendan/showthread.php?79887-Huong-dan-su-dung-may-ao-VirtualBox-toan-tap)

Bước 3 : Cấu hình hệ điều hành không giao diện CentOS ở phần Settings

Settings->General->type : Linux , version : Red Hat (64bit) 

Settings->network->adapter2->tích enables,attached to : Host-only Adapter

[link down CentOS](http://isoredirect.centos.org/centos/7/isos/x86_64/CentOS-7-x86_64-DVD-1804.iso)

Bước 4 : Chạy máy ảo mới tạo để cài đặt CentOs

***CentOS là hệ điều hành ko giao diện vì vậy mới đầu chỉ sử dụng được bàn phím***

***Phím ctrl sẽ giúp điều khiển con trỏ chuột ra và vào máy ảo vs máy thật***

- Chọn file iso ấn Enter
- Chọn centos 7(cái đầu tiên dồi ấn Enter)
- Chọn Continue
- Chọn Installation Destination dồi chọn Done
- Chọn Begin Installation
- Chọn setpassword và điền password. Chọn Done 
- Chọn Reboot sau khi cài đặt thành công
- Chọn dòng 7 (core)
- Login : root , password thì điền cái mà nãy mình setuppassword(phần này sẽ ko hiển thị gì cả gõ đúng pass thì sẽ dc chuyển tiếp)
- Gõ ip addr(xem ip của máy ảo)
- Lưu lại IP của máy ảo ở dòng Inet gần cuối ví dụ 1 địa chỉ như sau 192.168.56.101
- Cài đặt MobaXterm [link down](https://mobaxterm.mobatek.net/download-home-edition.html)
- Mở MobaXterm . Chọn Session -> SSH -> gõ cái địa chỉ IP trên vào để thao tác trong SentOs thông qua màn hình của MobaXterm
- Gõ tài khoản login . default là root nếu bạn ko setup thêm các account khác ở phần trước
- Gõ 2 lệnh sau để thông luồng 
   + dhclient
   + setenforce 0

Bước 5 : Cài đặt Laravel 5.6 trên  SentOs

***Note: Cài đặt môi trường mà lỗi hoặc ko đúng version thì các bạn remote hết cài lại nhé .Trường hợp bí quá thì làm lại từ bước 1 nhé 👎***
- Truy cập trang của Laravel và chọn version các bạn muốn cài và để ý các điều kiện cài. Ví dụ như mình cài bản 5.6 thì yếu cầu php=>7.1.3 . Hướng dẫn cài php 7.2
   + sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
   + sudo yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm
   + sudo yum install yum-utils
   + sudo subscription-manager repos --enable=rhel-7-server-optional-rpms
   + sudo yum-config-manager --enable remi-php72
   + sudo yum update
   + sudo yum search php72 | more
   + sudo yum install php72 php72-php-fpm php72-php-gd php72-php-json php72-php-mbstring php72-php-mysqlnd php72-php-xml php72-php-xmlrpc php72-php-opcache
   + [Link tham khảo](https://www.cyberciti.biz/faq/how-to-install-php-7-2-on-centos-7-rhel-7/)
- 
