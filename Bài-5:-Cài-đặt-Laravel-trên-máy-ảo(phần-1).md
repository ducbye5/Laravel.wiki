# Set up Laravel


Bước 1 : Cài đặt Vitualbox

[link down](https://www.virtualbox.org/wiki/Downloads)

Bước 2 : Tạo một phiên bản máy ảo trên virtualbox

[link hướng dẫn](http://vforum.vn/diendan/showthread.php?79887-Huong-dan-su-dung-may-ao-VirtualBox-toan-tap)

Bước 3 : Cấu hình hệ điều hành không giao diện CentOS ở phần Settings

- Settings->General->type : Linux , version : Red Hat (64bit) 

- Settings->network->adapter2->tích enables ; attached to : Host-only Adapter ; Name : Mặc định là cái #2 (trong trường hợp đến bước lấy IP máy ảo mà ko lấy dc thì sửa thành cái dưới )
  + Trong trường hợp đổi mà vẫn ko lấy dc IP thì thử như sau : cd etc/sysconfig -> cd network-scripts -> vi ifcfg-enp0s8 -> 'i' -> sửa ONBOOT = yes -> 'Esc' -> :wq -> poweroff

- [link down CentOS](http://isoredirect.centos.org/centos/7/isos/x86_64/CentOS-7-x86_64-DVD-1804.iso)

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
- Gõ ip addr(xem ip của máy ảo). Nếu ko hiện thì gõ lần lượt như sau : 
   + cd /etc/sysconfig/
   + ls
   + network-scripts
   + ifcfg-enp0s8
   + ONBOOT=yes
   + poweroff . Mở lại và tiếp tục
- Lưu lại IP của máy ảo ở dòng Inet gần cuối ví dụ 1 địa chỉ như sau 192.168.56.101
- Cài đặt MobaXterm [link down](https://mobaxterm.mobatek.net/download-home-edition.html)
- Mở MobaXterm . Chọn Session -> SSH -> gõ cái địa chỉ IP trên vào để thao tác trong SentOs thông qua màn hình của MobaXterm
- Gõ tài khoản login .  root là tài khoản quyền cao nhất nếu bạn  setup thêm các account khác ở phần trước thì có thể sử dụng chúng
- Gõ 2 lệnh sau để thông luồng (Khi đang cài mà tắt đi sau đó mở lại để cài tiếp thì vẫn cần chạy 2 lệnh này)
   + dhclient
   + setenforce 0

Bước 5 : Cài đặt môi trường

***Note: Cài đặt môi trường mà lỗi hoặc ko đúng version thì các bạn remote hết cài lại nhé .Trường hợp bí quá thì làm lại từ bước 1 nhé 👎***
- Truy cập trang của Laravel và chọn version các bạn muốn cài và để ý các điều kiện cài. Ví dụ như mình cài bản 5.6 thì yếu cầu php=>7.1.3 . Hướng dẫn cài php 7.2
   + yum install epel-release
   + rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm
   + yum install mod_php72w php72w-opcache
   + yum install -y php72w php72w-curl php72w-common php72w-cli php72w-mysql php72w-mbstring php72w-fpm php72w-xml php72w-pdo php72w-zip
   + [Link tham khảo](https://www.cyberciti.biz/faq/how-to-install-php-7-2-on-centos-7-rhel-7/)
- Cài đặt Apache or Ngix
   + Apache : yum install httpd
   + Ngix : 
- Cài đặt Database . Ở đây mình dùng MariaDB
   + vi /etc/yum.repos.d/MariaDB.repo -> ấn 'I' ->(sau đó chèn cả đoạn code dưới đây vào )-> Esc -> gõ ':wq' -> Enter

         [mariadb]
         name = MariaDB
         baseurl = http://yum.mariadb.org/10.1/centos7-amd64
         gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
         gpgcheck=1

   + Không muốn thao tác trên màn hình Vim thì có thể làm theo hướng dẫn này [link](https://downloads.mariadb.org/mariadb/repositories/#mirror=nethub&distro=CentOS&distro_release=centos7-amd64--centos7&version=10.3)
   + Nếu mấy đoạn đường dẫn ở mấy file trên mà chạy vẫn ra lỗi download do mạng chậm thì có thể dùng đoạn code sau 

         [mariadb]
         name = MariaDB
         baseurl = https://mirrors.tuna.tsinghua.edu.cn/mariadb/yum/10.2/centos7-amd64
         gpgkey=https://mirrors.tuna.tsinghua.edu.cn/mariadb/yum//RPM-GPG-KEY-MariaDB
         gpgcheck=1

   + yum install MariaDB-server MariaDB-client -y
   + systemctl start mariadb
   + systemctl enable mariadb
   + systemctl status mariadb
   + mysql_secure_installation -> Enter -> N -> Y -> Y -> Y -> Y
   + mysql -V
   + mysqld --print-defaults
   + mysql -u root -p
   + exit;
   + [link hướng dẫn](https://www.tecmint.com/install-mariadb-in-centos-7/)

Bước 6 : Cài đặt Laravel 5.6 trên  SentOs (trường hợp  sử dụng Vagrant để tạo 1 box môi trường thì xem ở bài tiếp theo [Bài 6](https://github.com/ducbye5/Laravel/wiki/B%C3%A0i-6:-C%C3%A0i-%C4%91%E1%BA%B7t-Laravel-tr%C3%AAn-m%C3%A1y-%E1%BA%A3o(ph%E1%BA%A7n-2)))

- Cài đặt Laravel [link -> 4,5,6 lưu ý cài đường dẫn cho đúng](https://tecadmin.net/install-laravel-framework-on-centos/)
   + Nên để down source laravel trong thư mục src/www/html thay vì như hướng dẫn là src/www
   + Nếu chay local thì nên tắt tường lửa [link](https://www.liquidweb.com/kb/how-to-stop-and-disable-firewalld-on-centos-7/)
   + Config lại apache or ngix [link->xem ở mục 8,9](https://www.rosehosting.com/blog/install-laravel-on-centos-7/)
     + Hướng dẫn trên xài 'nano' còn của mình đang xài là 'vi' nhé
   + Cài xong thì các bạn chỉ cần chạy cái địa chỉ IP của máy ảo là đường dẫn của project nhé. Nếu gặp lỗi 'storage' thì gõ thêm lệnh 'chcon -R -t httpd_sys_rw_content_t storage'

***Trong quá trình cài gặp vài lỗi nhỏ thì các bạn tự fix***