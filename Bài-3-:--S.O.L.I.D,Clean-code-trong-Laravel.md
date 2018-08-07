# SOLID

### Nội dung

- S : *Single responsibility principle* => Một class chỉ nên giữ 1 trách nhiệm duy nhất
- O : *Open/Closed Principle* => Có thể thoải mái mở rộng 1 module, nhưng hạn chế sửa đổi bên trong module đó
- L : *Liskov substitution principle* => Trong một chương trình, các object của class con có thể thay thế class cha mà không làm thay đổi tính đúng đắn của chương trình
- I : *Interface segregation principle* => Thay vì dùng 1 interface lớn, ta nên tách thành nhiều interface nhỏ, với nhiều mục đích cụ thể
- D : *Dependency inversion principle* => Các module cấp cao không nên phụ thuộc vào các module cấp thấp. Cả 2 nên phụ thuộc vào abstraction . Interface (abstraction) không nên phụ thuộc vào chi tiết, mà ngược lại. (Các class giao tiếp với nhau thông qua interface, không phải thông qua implementation.)

# Clean Code

### Nội dung

***Biến***

- Use Intention-Revealing Names : Đặt tên có nghĩa(rất khó)
- Avoid Disinformation : Tránh sai lệch nghĩa
- Make Meaningful Distinctions : Tạo được sự khác biệt về ý nghĩa 
- Pick One Word per Concept : Đồng nhất
- ....

***Function***

- Small : function nên nhỏ ko nên có độ dài vượt quá khoảng 20 dòng (cái này tùy từng người)
- Blocks And Indenting
- Do One Thing : Mỗi function chỉ nên đảm nhận 1 nhiệm vụ
- One Level of Abstraction per Function
- Reading Code from Top to Bottom: The Stepdown Rule
- Switch Statements
- Have No Side Effects.
- Don't Repeat Yourself
- Use Descriptive Names
- Function Arguments
- ...


# Ví dụ

### Một mô hình code : Model => Repository => Service => Controller => View

# Tài liệu tham khảo

- [link 1](https://toidicodedao.com/2015/03/24/solid-la-gi-ap-dung-cac-nguyen-ly-solid-de-tro-thanh-lap-trinh-vien-code-cung/)
- [link 2](https://viblo.asia/p/clean-code-series-part-1-introduction-RQqKLx36K7z)
- [link 3](https://toidicodedao.com/tag/clean-code/)
- [link 4](https://techtalk.vn/dat-ten-bien-nhu-the-nao-de-chuan-clean-code.html)