# Phân tích lỗi: bộ đệm điểm GPS

## 1. _size và _capacity sau 6 lần append (mã hiện tại)

| Lần append | _size | _capacity | Số tham chiếu chép thêm |
|---|---|---|---|
| 1 | 1 | 1 | 0 |
| 2 | 2 | 3 | 1 |
| 3 | 3 | 3 | 0 |
| 4 | 4 | 5 | 3 |
| 5 | 5 | 5 | 0 |
| 6 | 6 | 7 | 5 |

Vì sao len ra 7: vì phương thức `__len__` trong mã cũ trả về `self._capacity` thay vì `self._size`. Sau 6 lần append, sức chứa `_capacity` là 7 (gồm 6 phần tử thật và 1 ô dự phòng) nên `len(points)` trả về 7.

## 2. Chỉ số _normalize_index cho qua; chỉ số trỏ vào ô dự phòng

Với 6 điểm (`_size = 6`, `_capacity = 7`), `_normalize_index` đổi chỉ số âm bằng `index += self._size` (cộng 6) rồi kiểm tra `0 <= index < self._capacity` (tức `< 7`).

- Các chỉ số được cho qua: chỉ số dương `0, 1, 2, 3, 4, 5, 6` và chỉ số âm `-6, -5, -4, -3, -2, -1`.
- Chỉ số trỏ vào ô dự phòng: chỉ số `6` (đọc `_data[6]` ra `None` thay vì báo lỗi `IndexError`). Cần sửa điều kiện kiểm tra thành `0 <= index < self._size`.

## 3. Tổng số lần chép khi mở rộng thêm 2 ô; Big-O

Khi mỗi lần mở rộng chỉ cộng thêm 2 ô (bắt đầu từ `_capacity = 1`), mảng phải mở rộng tại các mốc `_size` bằng `1, 3, 5, 7, ...`.

Với n chẵn, đặt `k = n / 2`, các mốc mở rộng là `1, 3, 5, ..., 2k - 1`. Tổng số tham chiếu đã chép là:
`1 + 3 + 5 + ... + (2k - 1) = k^2 = (n / 2)^2 = n^2 / 4`.

Kiểm tra với `n = 10.000`: `k = 5.000` -> `5.000^2 = 25.000.000` tham chiếu (khớp đúng kết quả in ra của mã cũ).

Big-O của một lần append trung bình: tổng cho n lần là O(n^2), chia cho n lần nên trung bình mỗi lần append là O(n).

## 4. Các lần mở rộng khi gấp đôi; vì sao 16.383

Khi đổi sang `_capacity * 2`, với 10 điểm GPS các lần mở rộng gồm:
- Lần append 2 (_size = 1): 1 → 2, chép 1 tham chiếu
- Lần append 3 (_size = 2): 2 → 4, chép 2 tham chiếu
- Lần append 5 (_size = 4): 4 → 8, chép 4 tham chiếu
- Lần append 9 (_size = 8): 8 → 16, chép 8 tham chiếu
Tổng số tham chiếu đã chép khi ghi 10 điểm: `1 + 2 + 4 + 8 = 15`.

Vì sao 10.000 điểm chép 16.383 tham chiếu: vì `8.192 < 10.000 <= 16.384` (`2^13 < 10.000 <= 2^14`), mảng mở rộng tại các mốc `1, 2, 4, 8, ..., 8.192`. Tổng số tham chiếu đã chép là `1 + 2 + 4 + ... + 8.192 = 2^14 - 1 = 16.383`.

## 5. Bộ nhớ dự phòng lớn nhất; đánh đổi

Bộ nhớ dự phòng nhiều nhất xảy ra ngay sau khi mở rộng gấp đôi và thêm 1 phần tử (từ `2^k` lên `2^(k+1)` ô, lúc đó có `2^k + 1` phần tử thật và `2^k - 1` ô trống). Như vậy số ô dự phòng lớn nhất gần bằng số phần tử đang lưu (xấp xỉ 50% sức chứa).

Đánh đổi: chấp nhận dư thêm tối đa khoảng 1 lần bộ nhớ (vẫn giữ mức bộ nhớ O(n)) để giảm số lần mở rộng xuống rất ít, giúp thao tác append đạt O(1) khấu hao thay vì O(n).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Mảng rỗng: `a = DynamicArray()`, gọi `len(a)` và `a[0]` | `len(a) == 0`, `a[0]` báo `IndexError` | Đạt |
| Đọc chỉ số `size`: mảng 6 điểm, đọc `a[6]` | Báo `IndexError("Chỉ số ngoài phạm vi phần tử")` | Đạt |
| Đọc chỉ số `-size`: mảng 5 điểm, đọc `a[-5]` | `"GPS1"` | Đạt |
| 8 lần append (đúng lúc đầy): mảng 8 điểm | `len(a) == 8`, `a.copies == 7` (`_capacity == 8`) | Đạt |
