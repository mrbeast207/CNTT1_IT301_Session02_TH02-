#  Phân tích và thiết kế: kho sách Fahasa

1. Input / Output

- Chức năng 1 (Xem kho): không cần nhập gì, lấy thẳng list `books`. Đúng thì in từng cuốn có đánh số từ 1 rồi in dòng `Tổng: <a> đầu sách, <b> cuốn, trị giá <c>.`. Kho rỗng thì in `Kho sách đang trống.`.

- Chức năng 2 (Nhập sách): nhập mã `str`). Có rồi thì nhập thêm số lượng `str`), cộng dồn, in `Mã đã có: <tên> (tồn <tồn>).` và `Đã cộng thêm sách. Tồn mới: <mới>.`. Chưa có thì nhập tên, giá, số lượng `str` hết), thêm cuối list, in `Đã thêm sách mới <MÃ>. Kho có <n> đầu sách.`. Lỗi thì báo `Lỗi: ...` (mã/tên trống, trùng mã, giá hoặc số lượng <= 0 hoặc gõ linh tinh) và giữ nguyên kho.

- Chức năng 3 (Bán sách): nhập mã và số lượng bán `str`). Hợp lệ thì trừ tồn, in `Đã bán. <tên> còn <còn lại> cuốn.` (bán hết thì còn 0). Lỗi mã không có, số lượng sai hoặc bán quá tồn thì báo `Lỗi: ...` và không trừ tồn.

- Chức năng 4 (Top 3): không nhập gì, lấy top 3 tồn nhiều nhất (bằng nhau giữ thứ tự trong kho). Kho rỗng thì in `Kho sách đang trống.`.

- Menu & thoát (5): nhập lựa chọn `15`). Chọn `5` in `Đã đóng sổ kho. Hẹn gặp lại!` rồi thoát. Nhập bậy ngoài `15` thì in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hỏi lại.

2. Luồng chương trình

Chạy `make_books()` lấy data mẫu rồi lặp while True: in menu -> nhận lựa chọn -> if/elif gọi hàm tương ứng (chức năng 2, 3 bọc try/except bắt `ValueError` để khỏi sập chương trình) -> chọn 5 thì break -> nhập sai thì báo lỗi rồi lặp tiếp.

 3. Top 3 và thứ tự của kho; bộ nhớ phụ

- Không sort thẳng trên `books` vì làm thế sẽ đổi luôn thứ tự gốc của kho sau khi xem top 3, nhìn list kho bị lệch.

- Dùng `sorted(books, key=lambda b: -b[2])[:k]` tạo thêm list mới rồi cắt nên tốn bộ nhớ phụ O(n) theo số đầu sách n.

4. Big-O

- Chức năng 1: O(n), phải duyệt hết n cuốn để in và cộng tổng.

- Chức năng 2: O(n), tìm mã duyệt tối đa n phần tử, cộng hoặc append cuối list thì O(1).

- Chức năng 3: O(n), tìm mã mất tối đa n bước, trừ tồn mất O(1).

- Chức năng 4: O(n log n) vì dùng `sorted` sắp xếp n cuốn rồi mới lấy top 3.[cite: 1, 2, 3, 4]
