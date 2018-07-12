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

Bước 4 : Share folder project giữa máy ảo và máy thật

- vagrant rsync-auto(Mở command khác để thao tác sau khi gõ lệnh này)
- đường dẫn project phải sửa lại thành đường dẫn mới từ file share ở trên máy ảo(xem lại bước 6 [bài trước](https://github.com/ducbye5/Laravel/wiki/B%C3%A0i-5:-C%C3%A0i-%C4%91%E1%BA%B7t-Laravel-tr%C3%AAn-m%C3%A1y-%E1%BA%A3o(ph%E1%BA%A7n-1)) )



  