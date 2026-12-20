# Phân tích và thiết kế: lượt dùng mã khuyến mãi

## 1. Input / Output

| Hàm / phương thức | Đầu vào | Trường hợp thường | Trường hợp biên / bị từ chối |
|---|---|---|---|
| `normalize(text)` (có sẵn) | `text: str` | `str` đã bỏ khoảng trắng đầu/cuối và viết hoa | Dùng để mọi cách viết như `" kh001 "` và `"KH001"` có cùng biểu diễn |
| `PromoBook.add_code(code, max_uses)` | `code: str`, `max_uses: int` | Chuẩn hóa mã, lưu lượt ban đầu và trả `"Đã thêm mã {code} ({max_uses} lượt)"` | Mã đã tồn tại: `"Mã đã tồn tại: {code}"`, không ghi đè. `max_uses < 1`: `"Số lượt không hợp lệ: {max_uses}"`, không thêm mã. Kiểm tra trùng trước nên mã trùng vẫn báo đã tồn tại |
| `PromoBook.use(customer, code)` | `customer: str`, `code: str` | Khi mã có tồn tại, khách chưa dùng cặp này và còn lượt: trừ một lượt, lưu cặp đã dùng và trả thông báo áp dụng với số lượt mới | Theo thứ tự: mã không có -> `"Mã không tồn tại: {code}"`; cặp đã dùng -> `"{customer} đã dùng mã {code}"`; hết lượt -> `"Mã {code} đã hết lượt"`. Từ chối không đổi dữ liệu. Khách dùng mã khác vẫn được |
| `PromoBook.remaining(code)` | `code: str` | Trả `int` số lượt còn lại, kể cả `0` | Mã không tồn tại trả `-1`; mã cũng được chuẩn hóa trước khi tra cứu |

## 2. Chạy tay use của kịch bản

Mã có sẵn đúng **năm** lệnh `use`, không phải sáu. Bảng dưới ghi đủ năm lệnh thực tế và thêm một lệnh thứ sáu sau kịch bản để đáp ứng yêu cầu chạy tay sáu lệnh.

| # | Lệnh `use` | Lượt còn lại XANH50 | Các cặp (khách, mã) đã dùng sau lệnh | Thông báo |
|---|---|---:|---|---|
| 1 | `use("KH001", "XANH50")` | 1 | `{("KH001", "XANH50")}` | `Áp dụng XANH50 cho KH001 (còn 1 lượt)` |
| 2 | `use("kh001", " xanh50")` | 1 | `{("KH001", "XANH50")}` | `KH001 đã dùng mã XANH50` |
| 3 | `use("KH002", "XANH50")` | 0 | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Áp dụng XANH50 cho KH002 (còn 0 lượt)` |
| 4 | `use("KH003", "XANH50")` | 0 | Không đổi | `Mã XANH50 đã hết lượt` |
| 5 | `use("KH003", "TET2026")` | 0 | Không đổi | `Mã không tồn tại: TET2026` |
| 6 (bổ sung) | `use("KH004", "XANH50")` | 0 | Không đổi | `Mã XANH50 đã hết lượt` |

## 3. Thiết kế dữ liệu và khóa tuple

`_remaining_uses` là dict `{mã_đã_chuẩn_hóa: số_lượt_còn_lại}` để truy vấn số lượt bằng tra cứu dict trung bình O(1). `_used` là set các cặp `(khách_đã_chuẩn_hóa, mã_đã_chuẩn_hóa)` để kiểm tra khách đã dùng mã đó chưa bằng tra cứu set trung bình O(1).

Tuple phù hợp làm khóa/phần tử set vì cặp có thứ tự và bất biến; tuple gồm hai chuỗi cũng hashable. Nhờ vậy khách và mã được nhận diện cùng nhau, khách có thể dùng mã khác, và hai cặp đảo thứ tự vẫn là hai khóa khác nhau. Không cần quét toàn bộ khách của mã.

## 4. Thứ tự kiểm tra

`use` kiểm tra mã tồn tại trước, rồi cặp đã dùng, rồi số lượt. Thứ tự quyết định lý do được trả về khi một yêu cầu đồng thời vi phạm nhiều điều kiện. Ví dụ mã `A` có một lượt: `KH1` dùng thành công làm số lượt còn 0; `KH1` gọi lại `A` phải nhận `"KH1 đã dùng mã A"` theo đặc tả. Nếu kiểm tra hết lượt trước đã dùng thì cùng yêu cầu sẽ bị báo `"Mã A đã hết lượt"`, sai ưu tiên thông báo.

## 5. Chi phí nếu dùng list

Với dữ liệu 100.000 yêu cầu của bẫy 5, nếu mỗi mã lưu khách đã dùng bằng list và kiểm tra trùng trước lượt còn lại, số phép so sánh xấp xỉ **3,2 tỷ**:

- 60.000 khách thành công lần đầu: `0 + 1 + ... + 59.999` = 1.799.970.000 phép so sánh.
- 20.000 khách mới sau khi đã hết quota: mỗi lần quét 60.000 khách mà chưa thấy, tổng 1.200.000.000.
- 20.000 khách đầu tiên dùng lại: vị trí tìm thấy từ 0 đến 19.999, tổng `1 + ... + 20.000` = 200.010.000.

Tổng 3.199.980.000. Set kiểm tra membership trung bình O(1), tránh phép quét tuyến tính này.

## 6. Kịch bản riêng: ba khách, mã hai lượt, có khách dùng lại

Lệnh dự đoán (mã `TET` đã được thêm với 2 lượt): KH-A dùng, KH-B dùng, KH-A dùng lại, KH-C dùng. Dự đoán trước khi chạy:

| Lệnh | Dự đoán |
|---|---|
| `use("KH-A", "TET")` | `Áp dụng TET cho KH-A (còn 1 lượt)` |
| `use("KH-B", "TET")` | `Áp dụng TET cho KH-B (còn 0 lượt)` |
| `use("KH-A", "TET")` | `KH-A đã dùng mã TET` (đã dùng được ưu tiên hơn hết lượt) |
| `use("KH-C", "TET")` | `Mã TET đã hết lượt` |

Chạy thực tế trả đúng bốn thông báo trên; lượt còn lần lượt `1, 0, 0, 0`. Set cặp đã dùng lần lượt `{("KH-A", "TET")}`, thêm `("KH-B", "TET")`, rồi giữ nguyên ở hai lệnh bị từ chối.

## 7. Bộ dữ liệu thử

| Đầu vào / thao tác | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---|---|---|
| Thêm `"a"` với 2 lượt; thêm lại `" A "` với 9; thêm `"B"` với 0 | Thêm mã A; báo trùng A; báo lượt 0 không hợp lệ; A còn 2, B là -1 | Đúng như dự đoán: `Đã thêm mã A (2 lượt)` / `Mã đã tồn tại: A` / `Số lượt không hợp lệ: 0`; còn `2`, `-1` |
| Thêm X với 2; KH1 dùng X hai lần | Lần đầu thành công còn 1; lần sau báo đã dùng; X còn 1 | Đúng như dự đoán; `Áp dụng X cho KH1 (còn 1 lượt)` rồi `KH1 đã dùng mã X`; còn 1 |
| Thêm A và B mỗi mã 1; KH1 dùng cả hai | Cả hai lần thành công, mỗi mã còn 0 | Đúng như dự đoán: `Áp dụng A cho KH1 (còn 0 lượt)` và `Áp dụng B cho KH1 (còn 0 lượt)` |
| Thêm Z với 1; KH1 dùng Z rồi KH2 dùng Z | KH1 thành công, KH2 nhận hết lượt; Z không âm và còn 0 | Đúng như dự đoán: áp dụng còn 0, rồi `Mã Z đã hết lượt`; còn 0 |
| Thêm `" x "` với 1; khách `" kh1 "` dùng `"X"`; hỏi remaining `" x "` | Các chuỗi chuẩn hóa thành X/KH1; áp dụng thành công, còn 0 | Đúng như dự đoán: `Áp dụng X cho KH1 (còn 0 lượt)`; remaining 0 |
| 100.000 yêu cầu, 80.000 khách, mã TET quota 60.000 | Đúng 60.000 lần thành công, còn 0; lần cuối là khách KH019999 dùng lại nên bị báo đã dùng | Đúng như dự đoán: 60.000 cặp đã dùng, còn 0; cuối `KH019999 đã dùng mã TET`; test giới hạn 2 giây qua |

## 8. Độ phức tạp

Gọi `L` là độ dài chuỗi đầu vào, `c` là số mã và `u` là số cặp khách-mã được áp dụng thành công.

| Hàm / phương thức | Thời gian trung bình | Bộ nhớ phụ / lưu trữ | Lý do |
|---|---|---|---|
| `normalize(text)` | O(L) | O(L) cho chuỗi kết quả | Cắt khoảng trắng và chuyển chữ hoa theo độ dài chuỗi |
| `PromoBook.__init__` | O(1) | O(1) | Tạo dict và set rỗng |
| `add_code` | O(L_code) trung bình | O(L_code) nếu mã mới | Chuẩn hóa, rồi tra cứu/thêm dict trung bình O(1); trùng hoặc không hợp lệ không lưu dữ liệu |
| `use` | O(L_customer + L_code) trung bình | O(1) tạm thời; O(1) lưu thêm nếu thành công | Chuẩn hóa, tra dict và set trung bình O(1), cập nhật lượt và thêm một tuple. Từ chối không đổi trạng thái |
| `remaining` | O(L_code) trung bình | O(L_code) tạm thời | Chuẩn hóa rồi tra dict trung bình O(1) |
| Toàn bộ sổ mã | — | O(c + u) | Lưu mỗi mã một lượt còn lại và mỗi lần áp dụng thành công một cặp duy nhất |
