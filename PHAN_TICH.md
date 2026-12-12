# Phân tích và thiết kế: quầy thuốc Long Châu

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem quầy thuốc | Lựa chọn "1" (str) | Mỗi thuốc một dòng: [i]. [mã] \| [tên] \| [số hộp] hộp, cuối cùng in Đang lưu [size]/[capacity] ô, đã chép [copies] lần | Không có |
| 2. Nhập thuốc | Lựa chọn "2" (str), mã thuốc (str), tên thuốc (str), số hộp (str → int) | Mã mới: Đã thêm mới [MÃ]: còn [n] hộp.; Mã đã có: Đã cộng thêm [MÃ]: còn [n] hộp. | Lỗi: Mã thuốc phải có dạng LC và 3 chữ số; Lỗi: Số hộp phải là số nguyên dương; Lỗi: Tên thuốc không được để trống |
| 3. Tra cứu thuốc | Lựa chọn "3" (str), mã thuốc (str) | Tìm thấy: Vị trí [vị trí]: [tên], còn [n] hộp (so sánh [checks] mã).; Không thấy: Không có thuốc này (so sánh [checks] mã). | Không có (nếu không tìm thấy thì thông báo không có thuốc) |
| 4. Bán thuốc | Lựa chọn "4" (str), mã thuốc (str), số hộp (str → int) | Đã bán [MÃ]: còn [n] hộp. | Lỗi: Không có thuốc [MÃ]; Lỗi: Số hộp phải là số nguyên dương; Lỗi: Không đủ hàng: còn [n] hộp |
| 5. Thoát | Lựa chọn "5" (str) | Đã đóng quầy. Chúc sức khỏe! và dừng chương trình | Không có |
| Lựa chọn khác | Chuỗi bất kỳ ngoài "1"–"5" (str) | — | Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Khởi tạo shelf = make_shelf() chứa 3 thuốc mẫu (LC101, LC102, LC103) với size = 3, capacity = 4, và đặt lại copies = 0, checks = 0.
2. Lặp vô hạn (while True):
   - Gọi show_menu() để in danh sách 5 chức năng.
   - Đọc choice = input("Chọn chức năng (1-5): ").strip().
   - Dùng match choice: để rẽ nhánh:
     - "1": gọi show_shelf(shelf) in danh sách thuốc và trạng thái bộ nhớ.
     - "2": nhập mã, tên, số hộp; gọi receive(shelf, code, name, qty_text) trong try ... except ValueError để in kết quả thêm/cộng hoặc Lỗi: [thông báo].
     - "3": nhập mã; đặt lại shelf.checks = 0, gọi shelf.find(code) và in vị trí (đánh số từ 1) hoặc thông báo không có kèm số lần so sánh shelf.checks.
     - "4": nhập mã, số hộp; gọi sell(shelf, code, qty_text) trong try ... except ValueError để in số hộp còn lại hoặc Lỗi: [thông báo].
     - "5": in Đã đóng quầy. Chúc sức khỏe! và break thoát vòng lặp.
     - _: in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và quay lại menu.

## 3. Mảng động khi thêm 1 đến 9 thuốc

Khởi tạo DrugArray() ban đầu có size = 0, capacity = 1, copies = 0.

| Lần thêm | size | capacity | copies |
|---|---|---|---|
| 1 | 1 | 1 | 0 |
| 2 | 2 | 2 | 1 |
| 3 | 3 | 4 | 3 |
| 4 | 4 | 4 | 3 |
| 5 | 5 | 8 | 7 |
| 6 | 6 | 8 | 7 |
| 7 | 7 | 8 | 7 |
| 8 | 8 | 8 | 7 |
| 9 | 9 | 16 | 15 |

Tổng số lần chép khi thêm n thuốc:
- Khi n = 1: 0 lần chép.
- Khi n >= 2: mỗi lần mảng đầy ở các mốc lũy thừa của 2 (1, 2, 4, ..., 2^k < n), ta phải chép toàn bộ phần tử hiện có sang vùng nhớ mới gấp đôi, nên tổng số lần chép là 1 + 2 + 4 + ... + 2^k = 2^(k+1) - 1 < 2n (với k = floor(log2(n - 1))).
- Ví dụ: với n = 9 thì tổng số lần chép là 1 + 2 + 4 + 8 = 15; với n = 100.000 thì tổng số lần chép là 2^17 - 1 = 131.071.

## 4. Tìm theo mã và Big-O

| Thao tác | Big-O | Lý do |
|---|---|---|
| DrugArray.get(i) | O(1) | Truy cập trực tiếp phần tử tại chỉ số i trong mảng _data. |
| DrugArray.append(item) | O(1) amortized (xấu nhất O(n)) | Thường chỉ gán vào _data[size] trong O(1); chỉ khi đầy mới nhân đôi và chép n phần tử (O(n)), nhưng tổng số lần chép sau n lần thêm là < 2n nên trung bình mỗi lần là O(1). |
| DrugArray.find(code) | O(n) | Tìm kiếm tuyến tính từ chỉ số 0 đến size - 1, trường hợp xấu nhất phải so sánh cả n mã. |
| DrugArray.items() | O(n) | Tạo danh sách mới gồm đúng n phần tử đang lưu trong _data. |
| receive(shelf, code, name, qty_text) | O(n) | Phải gọi shelf.find (O(n)) để kiểm tra mã đã tồn tại chưa; phần cộng dồn hoặc append là O(1) amortized. |
| sell(shelf, code, qty_text) | O(n) | Phải gọi shelf.find (O(n)) để tìm vị trí thuốc theo mã; việc kiểm tra tồn kho và trừ số hộp là O(1). |
