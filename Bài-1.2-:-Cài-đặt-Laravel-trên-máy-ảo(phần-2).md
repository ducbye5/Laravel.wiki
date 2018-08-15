Bước 1 : Cài đặt phần mềm

- Vitulbox
- Git
- Vagrant

Bước 2 : Tạo thư mục gốc chứa box gốc (mình sử dụng CentOs7 là hệ điều hành)

- Tạo thư mục và mở git lên sau đó gõ 2 lệnh sau
  + vagrant init centos/7
  + vagrant up
  + vagrant ssh

Bước 3 : Cài đặt môi trường. Tham khảo bài trước

- su -  . Nhập pass là vagrant
- php
- apache or ngix
- mariaDB or phpadmin theo hướng dẫn ở dưới

Bước 4 : Share folder project giữa máy ảo và máy thật

- vagrant rsync-auto(Mở command khác để thao tác sau khi gõ lệnh này)
- đường dẫn project phải sửa lại thành đường dẫn mới từ file share ở trên máy ảo(xem lại bước 6 [bài trước](https://github.com/ducbye5/Laravel/wiki/B%C3%A0i-1.1-:-C%C3%A0i-%C4%91%E1%BA%B7t-Laravel-tr%C3%AAn-m%C3%A1y-%E1%BA%A3o(ph%E1%BA%A7n-1))
- Thêm đoạn code này 'Require all granted' trong phần </Directory>  ở [mục 6 trong link hướng dẫn sau](https://tecadmin.net/install-laravel-framework-on-centos/)

Bước 5 : Cài phpadmin 

- Cài phpadmin phù hợp với phiên bản php đang cài (của mình là 7.2). [Nếu cài MariaDB thì xem lại bài trước](https://github.com/ducbye5/Laravel/wiki/B%C3%A0i-5:-C%C3%A0i-%C4%91%E1%BA%B7t-Laravel-tr%C3%AAn-m%C3%A1y-%E1%BA%A3o(ph%E1%BA%A7n-1))
- Link hướng dẫn cài phpadmin [phpadmin](http://www.configserverfirewall.com/linux-tutorials/install-phpmyadmin-centos-7/)
- Nếu không cài được thì ta sẽ cài MariaDB và import file .sql lên DB từ command
  + systemctl start mariadb
  + mysql -u root -p
  + CREATE DATABASE mynewdatabase;
  + sudo mysql -u root -p mynewdatabase < mydatabase.sql (file .sql phải đặt trong thư mục của project vì project dc chia sẻ giữa máy thật và ảo)
  + [link tham khảo](https://websiteforstudents.com/export-import-mysql-mariadb-databases-ubuntu-17-04-17-10/)
- Chạy project. Nếu gặp lỗi SQL : *SQLSTATE[28000] [1045] Access denied for user 'root'@'localhost' (using password: YES) * thì làm như sau
  + để cập nhật password -> Enter  -> Y -> Y -> Y -> Y -> Y 
- Link hướng dẫn sử dụng mariaDB từ command
  + [link 1](https://www.tecmint.com/learn-mysql-mariadb-for-beginners/)
  + [link 2](https://www.tecmint.com/learn-mysql-mariadb-advance-functions-sql-queries/)
  + [link 3](https://www.tecmint.com/mysqladmin-commands-for-database-administration-in-linux/)
 
Bước 6 : Share gói môi trường vừa cài cho máy khác

- vagrant package --base my-virtual-machine
- Copy file .box sang thư mục khác và mở cmd lên -> vagrant box add [name mới] test.box
- vagrant init
- vagrant up

*Cấu hình lại đường dẫn project . Xem lại từ [Bài 1.1](https://github.com/ducbye5/Laravel/wiki/B%C3%A0i-1.1-:-C%C3%A0i-%C4%91%E1%BA%B7t-Laravel-tr%C3%AAn-m%C3%A1y-%E1%BA%A3o(ph%E1%BA%A7n-1))*
  



  