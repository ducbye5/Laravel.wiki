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
- mariaDB

Bước 4 : Tạo các box để sử dụng cho máy khác
  