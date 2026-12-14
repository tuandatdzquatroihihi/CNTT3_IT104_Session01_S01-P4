| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng | Hậu quả với người xem |
| :---: | :---: | :---: | :---: | :---: |
| <html lang="vi"> (dòng 2) | Giữ | Nội dung tiếng Việt, khai báo đúng ngôn ngữ | Trình kiểm không báo gì về dòng này | x |
| <head> (dòng 4-5) | Sửa | Để khi mở trên màn hình điện thoại thì trình duyệt tự căn chỉnh bộ giao diện cho phù hợp với view nhìn qua điện thoại | Trình duyệt bị nhỏ khi chưa thêm đoạn mã "<meta name="viewport" content="width=device-width, initial-scale=1.0">" | Hiển thị chữ nhỏ như đang lướt web trên màn hình máy tính mini |
| <td>Hội trường A2</td> (dòng 33) | Bỏ | Bị thừa | Đã có <td rowspan="2">Hội trường A2</td> rồi | Sẽ hiển thị 2 chữ hội trường A2 mất thẩm mỹ |
| <img src="images/doi-tinh-nguyen.png" width="400" height="240" alt="Đội tình nguyện Nắng Sớm"> (dòng 10) | Sửa | lỗi thiếu thuộc tính alt | Trình kiểm W3C báo lỗi về dòng này | Người dùng không có mô tả bằng chữ để nghe nội dung trong bức ảnh là gì hoặc khi ảnh không tải được thì không có dòng mô tả chú thích đó là ảnh gì |
| <meta charset="UTF-8"> (dòng 4) | Giữ | Khai báo bảng mã ký tự UTF-8 | Trình kiểm không báo gì về dòng này | x |
| <img src="images/doi-tinh-nguyen.png" width="350" height="210" alt="Đội tình nguyện Nắng Sớm"> (dòng 10) | Sửa | Trên màn hình 390px, ảnh rộng 400px sẽ vượt khung nhìn ra và cần phải xoay ngang màn hình | Kiểm thử khi chạy trang web trên màn hình 390px | Người xem sẽ cần phải trượt thanh ngang hoặc xoay màn hình để xem hết hình ảnh |
