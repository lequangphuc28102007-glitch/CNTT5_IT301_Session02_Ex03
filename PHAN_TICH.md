# Phân tích và thiết kế: check-in Vietjet

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (3 cách xem) | - `choice` (`str`): `"1"`, `"2"` hoặc `"3"`<br>- Nếu chọn `"2"` hoặc `"3"`: nhập thêm `k` (`str` ép sang `int > 0`) | - Chọn `1`: In toàn bộ hành khách dạng `<stt>. <mã> \| <tên> \| <kg> kg` và dòng `Tổng: <n> hành khách`<br>- Chọn `2` hoặc `3`: In tối đa `k` hành khách đầu hoặc cuối (nếu `k > n` thì in tất cả) | - `k` không phải số nguyên dương (`<= 0`, số thực, chữ, rỗng): `Lỗi: Số hành khách phải là số nguyên dương` |
| 2 | - `code_text` (`str`): 2 chữ cái + 3 chữ số<br>- `name` (`str`): chuỗi không rỗng<br>- `kg_text` (`str`): số nguyên `0..40` | - Chèn hành khách vào đúng vị trí tăng dần theo mã và in: `Đã check-in <MÃ> ở vị trí <i>/<n>.` | - Mã sai định dạng: `Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số`<br>- Mã đã tồn tại: `Lỗi: Mã đặt chỗ <MÃ> đã check-in`<br>- Họ tên trống: `Lỗi: Họ tên không được để trống`<br>- Hành lý sai: `Lỗi: Hành lý phải là số nguyên từ 0 đến 40 kg` |
| 3 (2 cách tìm) | - `choice` (`str`): `"1"` hoặc `"2"`<br>- `code_text` (`str`): mã đặt chỗ cần tìm | - Tìm thấy: `<Cách tìm>: <mã> \| <tên> \| <kg> kg (so sánh <c> mã).`<br>- Không thấy: `<Cách tìm>: không có <MÃ> (so sánh <c> mã).` | - Mã sai định dạng: `Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số` |
| 4 | - Không yêu cầu nhập thêm | - In: `Tổng hành lý: <tổng> kg. Vượt 20 kg: <số người> hành khách.` | - Danh sách rỗng vẫn tính bình thường (`0 kg`, `0 hành khách`) |
| Menu chính, menu phụ | - Menu chính: `choice` (`str` trong `"1".."5"`)<br>- Menu phụ (chức năng 1, 3): `choice` (`str`) | - Menu chính `1..4`: gọi chức năng tương ứng; `5`: in `Đóng quầy check-in. Chúc chuyến bay tốt đẹp!` và thoát chương trình | - Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`<br>- Menu phụ sai: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

1. Khởi tạo danh sách hành khách ban đầu bằng `make_passengers()` (6 hành khách mẫu đã sắp xếp tăng dần theo mã đặt chỗ).
2. Bắt đầu vòng lặp vô hạn `while True`:
   - Gọi `show_menu()` để hiển thị 5 chức năng của quầy check-in.
   - Đọc chuỗi lựa chọn từ người dùng (cắt khoảng trắng hai đầu).
   - Nếu chọn `"1"`: gọi `view_menu(passengers)` -> đọc lựa chọn menu phụ (`1`, `2`, `3`); kiểm tra tính hợp lệ của `k` qua `parse_count()`, trích xuất danh sách bằng `first_k()` / `last_k()` và in ra màn hình.
   - Nếu chọn `"2"`: gọi `checkin_menu(passengers)` -> nhập mã, tên, số kg -> gọi `check_in()` để kiểm tra dữ liệu và chèn đúng thứ tự; nếu ném `ValueError` thì bắt lỗi và in `Lỗi: <thông báo>`, danh sách giữ nguyên.
   - Nếu chọn `"3"`: gọi `find_menu(passengers)` -> chọn cách tìm (`1` tuần tự, `2` dừng sớm) -> chuẩn hóa mã bằng `normalize_code()` -> gọi `find_linear()` hoặc `find_early_stop()` -> in thông tin hành khách (hoặc không tìm thấy) kèm số lần so sánh.
   - Nếu chọn `"4"`: gọi `baggage_stats(passengers)` để tính tổng số kg và đếm số khách có hành lý `> 20 kg`, sau đó in kết quả thống kê.
   - Nếu chọn `"5"`: in câu chào kết thúc và thoát khỏi vòng lặp (`break`).
   - Nếu nhập giá trị khác: in thông báo lỗi nhập menu chính và quay lại đầu vòng lặp.

## 3. Số lần so sánh của hai cách tìm

| Mã | Tìm tuần tự | Tìm có dừng sớm |
|---|---|---|
| DN452 | 4 | 4 |
| CA000 | 6 | 3 |
| AA000 | 6 | 1 |
| ZZ999 | 6 | 6 |

**Nhận xét và Big-O:**
- **Khi nào dừng sớm có lợi:** Khi mã cần tìm **không có trong danh sách** và nằm ở đoạn đầu hoặc đoạn giữa theo thứ tự từ điển (ví dụ `AA000` chỉ tốn 1 lần so sánh thay vì 6; `CA000` chỉ tốn 3 lần thay vì 6, tiết kiệm 50% số bước).
- **Khi nào dừng sớm không có lợi:**
  1. Khi mã **có tồn tại** trong danh sách (cả hai cách đều dừng ngay khi gặp phần tử khớp, số lần so sánh bằng nhau, như `DN452` đều là 4).
  2. Khi mã **không có trong danh sách** nhưng lớn hơn mọi mã hiện có (như `ZZ999`, cả hai cách đều phải duyệt hết toàn bộ $n$ phần tử, đều tốn 6 lần so sánh).
- **Độ phức tạp Big-O xấu nhất:** Cả hai thuật toán đều có độ phức tạp thời gian trường hợp xấu nhất là $O(n)$ (xảy ra khi phần tử nằm ở cuối danh sách hoặc lớn hơn toàn bộ phần tử trong danh sách).

## 4. Chi phí check-in giữ thứ tự; bộ nhớ phụ của thống kê

- **Chi phí check-in giữ thứ tự theo $n$:**
  - *Bước tìm vị trí và kiểm tra trùng:* Duyệt tuyến tính danh sách từ đầu để phát hiện mã trùng và xác định chỉ số `insert_idx` đầu tiên có mã lớn hơn mã mới, tốn tối đa $n$ lần so sánh ($O(n)$).
  - *Bước chèn (`passengers.insert(insert_idx, ...)`):* Do `list` trong Python lưu trữ dưới dạng mảng động liền kề trong bộ nhớ, việc chèn vào vị trí `insert_idx` buộc phải dịch chuyển toàn bộ $n - \text{insert\_idx}$ phần tử đứng sau sang phải 1 ô (trường hợp xấu nhất chèn ở đầu danh sách tốn $n$ phép dịch chuyển, $O(n)$).
  - Tổng hợp cả hai bước tốn tối đa khoảng $2n$ thao tác cơ bản, độ phức tạp thời gian là $O(n)$.
- **Vì sao chức năng 4 chỉ cần bộ nhớ phụ $O(1)$:**
  - Hàm `baggage_stats(passengers)` duyệt trực tiếp trên danh sách `passengers` có sẵn bằng vòng lặp `for` và chỉ duy trì đúng **2 biến vô hướng** (`total_kg` và `over_limit_count`) để cộng dồn giá trị. Hàm không tạo ra bất kỳ cấu trúc dữ liệu trung gian nào (không tạo list lọc những người vượt 20 kg hay list chứa riêng số kg hành lý), nên dung lượng bộ nhớ cấp phát thêm là hằng số không phụ thuộc vào kích thước $n$ của danh sách $\Rightarrow$ bộ nhớ phụ $O(1)$.