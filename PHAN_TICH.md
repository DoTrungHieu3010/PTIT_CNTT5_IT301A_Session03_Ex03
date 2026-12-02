# Phân tích và thiết kế: check-in Vietjet

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| 1 | Cách xem (chuỗi 1, 2, 3); số người k | Cách 1 in hết kèm Tổng n hành khách; cách 2 in k người đầu; cách 3 in k người cuối | k sai: Lỗi: Số hành khách phải là số nguyên dương. Chọn sai: Lựa chọn không hợp lệ. |
| 2 | Mã đặt chỗ, họ tên, hành lý | Chèn đúng thứ tự tăng dần, in Đã check-in mã ở vị trí i/n. | Giữ nguyên danh sách và báo lỗi tương ứng: mã sai định dạng, mã đã check-in, họ tên trống, hành lý không phải số nguyên 0 đến 40 kg |
| 3 | Cách tìm (chuỗi 1, 2); mã đặt chỗ | In thông tin hành khách hoặc không có mã, kèm số lần so sánh | Mã sai: Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số. Chọn sai: Lựa chọn không hợp lệ. |
| 4 | Không nhập | Tổng hành lý và số hành khách vượt 20 kg | Danh sách rỗng in 0 kg và 0 hành khách |
| Menu chính, menu phụ | Lựa chọn chức năng | Chạy chức năng 1 đến 4; chọn 5 in lời chào và thoát | Menu chính sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. Menu phụ sai: Lựa chọn không hợp lệ. |

## 2. Luồng chương trình

Tạo danh sách mẫu gồm 6 hành khách đã xếp tăng dần theo mã
Lặp lại việc in menu chính và đọc lựa chọn từ 1 đến 5
Chọn 1: hiện menu phụ để xem toàn bộ, k người đầu hoặc k người cuối
Chọn 2: nhập mã, họ tên, hành lý, kiểm tra dữ liệu rồi chèn vào đúng vị trí tăng dần; nếu sai thì báo lỗi và giữ nguyên danh sách
Chọn 3: hiện menu phụ chọn tìm tuần tự hoặc tìm có dừng sớm, nhập mã hợp lệ rồi in kết quả và số lần so sánh
Chọn 4: duyệt danh sách tính tổng hành lý và số khách vượt 20 kg rồi in ra
Chọn 5: in lời chào và thoát vòng lặp. Nhập sai menu thì báo lỗi rồi hỏi lại

## 3. Số lần so sánh của hai cách tìm

| Mã | Tìm tuần tự | Tìm có dừng sớm |
| --- | --- | --- |
| DN452 | 4 | 4 |
| CA000 | 6 | 3 |
| AA000 | 6 | 1 |
| ZZ999 | 6 | 6 |

Nhận xét và Big-O:
-Dừng sớm có lợi khi mã không có trong danh sách và nhỏ hơn mã cuối, vì gặp mã lớn hơn là dừng ngay
-Dừng sớm không có lợi khi mã có trong danh sách hoặc lớn hơn mọi mã hiện có, số bước bằng nhau
-Độ phức tạp trường hợp xấu nhất của cả hai cách đều là O(n)

## 4. Chi phí check-in giữ thứ tự; bộ nhớ phụ của thống kê

-Check-in giữ thứ tự: kiểm tra trùng mã và tìm vị trí chèn tốn tối đa n bước, chèn vào danh sách phải dịch tối đa n phần tử sang phải, nên tổng thời gian là O(n)
-Thống kê hành lý: chỉ duyệt một vòng lặp và dùng 2 biến để cộng tổng kg và đếm số người vượt 20 kg, không tạo thêm list phụ, nên bộ nhớ phụ là O(1)
