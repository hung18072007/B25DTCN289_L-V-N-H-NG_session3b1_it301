# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả hợp lệ | Gặp bẫy |

| 1. Xem kho sách | Không nhập | In từng sách và dòng tổng | Kho rỗng báo Kho sách đang trống |
| 2. Nhập sách | Mã, số lượng, tên và giá nếu mã mới | Cộng tồn hoặc thêm sách mới vào cuối kho | Mã hoặc tên trống, giá hoặc số lượng sai báo Lỗi |
| 3. Bán sách | Mã sách, số lượng bán | Trừ tồn và báo số cuốn còn lại | Không có mã, quá tồn, số lượng sai báo Lỗi |
| 4. Top 3 tồn nhiều | Không nhập | In tối đa 3 sách tồn nhiều nhất | Kho rỗng báo Kho sách đang trống |
| Menu | Chọn số từ 1 đến 5 | Chạy mục tương ứng, chọn 5 thì thoát | Nhập ngoài 1 đến 5 báo Lựa chọn không hợp lệ |

## 2. Luồng chương trình
1. Tạo danh sách kho mẫu.
2. Lặp lại việc in menu và nhận lựa chọn từ 1 đến 5.
3. Chọn 1: in toàn bộ kho và tổng số sách, tổng cuốn, tổng trị giá.
4. Chọn 2: nhập mã sách, nếu có rồi thì cộng tồn, nếu mới thì nhập thêm tên, giá, số lượng rồi thêm vào cuối kho.
5. Chọn 3: nhập mã sách và số lượng bán rồi trừ tồn.
6. Chọn 4: lấy 3 đầu sách tồn nhiều nhất để in ra.
7. Chọn 5: in lời chào và dừng chương trình, nhập sai thì báo lỗi và hỏi lại.

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ
- Không dùng sort thẳng trên kho vì sẽ làm đảo thứ tự đầu sách gốc.
- Dùng sorted tạo bản sao đã sắp xếp để giữ nguyên kho gốc và giữ thứ tự khi bằng nhau.
- Bộ nhớ phụ: O(n) với n là số đầu sách.

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |

| 1. Xem kho sách | O(n) | Duyệt qua n đầu sách để in và tính tổng |
| 2. Nhập sách | O(n) | Tìm kiếm mã sách qua tối đa n đầu sách |
| 3. Bán sách | O(n) | Tìm kiếm mã sách qua tối đa n đầu sách |
| 4. Top 3 tồn nhiều nhất | O(n log n) | Sắp xếp bản sao n đầu sách theo số tồn |
