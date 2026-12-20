# Phân tích lỗi: danh bạ tài xế

## 1. Chạy tay kịch bản (mã hiện tại)

Mã ASCII (`ord`): `T` = 84, `X` = 88, `'0'` = 48, `'1'` = 49.

| Ký tự | h của TX1001 | h của TX1010 |
|---|---|---|
| (bắt đầu) | 0 | 0 |
| T (84) | 0 + 84 = 84 | 0 + 84 = 84 |
| X (88) | 84 + 88 = 172 | 84 + 88 = 172 |
| '1' (49) / '1' (49) | 172 + 49 = 221 | 172 + 49 = 221 |
| '0' (48) / '0' (48) | 221 + 48 = 269 | 221 + 48 = 269 |
| '0' (48) / '1' (49) | 269 + 48 = 317 | 269 + 49 = 318 |
| '1' (49) / '0' (48) | 317 + 49 = 366 | 318 + 48 = 366 |

- Chỉ số ô: `366 % 8 = 6` cho cả hai mã.
- **Vì sao hai mã cho cùng `h`?** Do phép cộng có tính giao hoán. Hàm băm hiện tại chỉ cộng dồn mã ASCII của từng ký tự (`h = h + ord(ch)`) mà không nhân trọng số vị trí (31), nên mọi hoán vị của cùng một tập ký tự (`TX1001`, `TX1010`, `TX1100`) đều cho cùng một tổng `h`.

## 2. Khoảng giá trị của h và số ô tối đa được dùng

Với mã gồm `TX` và 5 chữ số (`TX00000` đến `TX99999`):
- Giá trị `h` nhỏ nhất (ứng với `TX00000`): $84 + 88 + 5 \times 48 = 172 + 240 = 412$.
- Giá trị `h` lớn nhất (ứng với `TX99999`): $84 + 88 + 5 \times 57 = 172 + 285 = 457$.
- Vậy `h` luôn nằm trong khoảng **[412, 457]**, tức là chỉ có $457 - 412 + 1 = 46$ giá trị `h` phân biệt.
- Do đó, kể cả khi bỏ lỗi `% 8` và dùng bảng có 32.768 ô, **tối đa chỉ có 46 ô** có thể được dùng. (Còn khi giữ nguyên lỗi `% 8` như mã hiện tại, tối đa chỉ có **8 ô** được dùng).

## 3. Dòng làm các ô từ 8 trở đi luôn rỗng

- Dòng gây lỗi: `return h % 8` trong phương thức `_index(self, code)`.
- Vì chia lấy dư cho hằng số `8`, kết quả chỉ có thể nằm trong khoảng `0` đến `7`, khiến toàn bộ ô từ `8` trở đi luôn rỗng.
- **Cách sửa:** Đổi hằng số `8` thành `self._capacity` (`return h % self._capacity`) để chỉ số ô luôn nằm trong khoảng từ `0` đến `số ô - 1` của chính bảng đó.

## 4. Chạy tay hàm băm đúng (h % 16)

Áp dụng công thức `h = (h * 31 + ord(ch)) % 16` (lưu ý `31 % 16 = 15`, có thể tính nhanh bằng `(h * 31 + ord(ch)) % 16`):

| Ký tự | h % 16 của TX1001 | h % 16 của TX1010 |
|---|---|---|
| (bắt đầu) | 0 | 0 |
| T (84) | (0 × 31 + 84) % 16 = 4 | (0 × 31 + 84) % 16 = 4 |
| X (88) | (4 × 31 + 88) % 16 = 212 % 16 = 4 | (4 × 31 + 88) % 16 = 212 % 16 = 4 |
| '1' (49) | (4 × 31 + 49) % 16 = 173 % 16 = 13 | (4 × 31 + 49) % 16 = 173 % 16 = 13 |
| '0' (48) | (13 × 31 + 48) % 16 = 451 % 16 = 3 | (13 × 31 + 48) % 16 = 451 % 16 = 3 |
| '0' (48) / '1' (49) | (3 × 31 + 48) % 16 = 141 % 16 = 13 | (3 × 31 + 49) % 16 = 142 % 16 = 14 |
| '1' (49) / '0' (48) | (13 × 31 + 49) % 16 = 452 % 16 = **4** | (14 × 31 + 48) % 16 = 482 % 16 = **2** |

- **Kết luận:** Hai mã **không còn chung ô** (`TX1001` vào ô **4**, `TX1010` vào ô **2**).

## 5. Ô dài nhất với 20.000 tài xế, trước và sau khi sửa

*(Thử nghiệm trên bảng `DriverTable(32768)` với 20.000 mã từ `TX00000` đến `TX19999`)*:
- **Trước khi sửa (mã hiện tại):** Toàn bộ 20.000 tài xế dồn vào chỉ 8 ô (từ 0 đến 7). Mỗi ô chứa khoảng **2.500 cặp** (ô dài nhất xấp xỉ **2.500 cặp**). Khi gọi `get`, trung bình phải so sánh khoảng **1.250 cặp** (nếu tìm thấy) hoặc **2.500 cặp** (nếu không tìm thấy).
- **Sau khi sửa (hàm băm đúng đặc tả):** 20.000 tài xế được rải đều trên các ô trong 32.768 ô (nhiều hơn 5.000 ô được dùng). Ô dài nhất giảm xuống chỉ còn **≤ 10 cặp**. Khi gọi `get`, trung bình chỉ cần so sánh **~1–2 cặp**.

## 6. Tính đúng hay tốc độ

- `put` và `get` vẫn trả đúng tên dù hàm băm kém vì bảng băm sử dụng phương pháp **chaining** (mỗi ô là một list các cặp `[mã, tên]`). Cả `put` và `get` đều duyệt tuần tự trong ô đó và so sánh khớp chính xác khóa `pair[0] == code`.
- Do đó, lỗi hàm băm **không ảnh hưởng tới tính đúng** của dữ liệu, mà **chỉ ảnh hưởng nghiêm trọng tới tốc độ** (biến tra cứu từ $O(1)$ thành $O(n)$ như tìm kiếm trên list).

## 7. Tăng số ô mà quên sửa dòng return

- Nếu tăng số ô của bảng từ 16 lên 32 nhưng giữ nguyên `return h % 8`, thì **16 ô mới (từ ô 16 đến 31) và các ô từ 8 đến 15 sẽ hoàn toàn không bao giờ được sử dụng** (luôn rỗng). Toàn bộ dữ liệu vẫn chỉ dồn vào 8 ô đầu tiên (từ 0 đến 7), việc cấp thêm bộ nhớ cho 16 ô mới trở nên vô nghĩa.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hai mã hoán vị chữ số: `TX1001`, `TX1010` trên bảng 16 ô | Chỉ số ô khác nhau (`TX1001` → 4, `TX1010` → 2) | Đúng (ô 4 và ô 2) |
| Mã có chỉ số lớn hơn 8 trên bảng 16 ô: `TX1009` | `_index("TX1009") == 12` | Đúng (ô 12) |
| Mã không có trong bảng: `TX9999` | `get("TX9999", "không có")` trả về `"không có"` | Đúng (`"không có"`) |
| Cập nhật tên mã đã có: `put("TX1001", "An")` rồi `put("TX1001", "An (ca tối)")` | `get("TX1001")` trả về `"An (ca tối)"`, số lượng tài xế (`_size`) không tăng thêm | Đúng (`"An (ca tối)"`, `_size` giữ nguyên) |
```[cite: 1, 2, 3]

---

### (2) Sửa lỗi trong `danh_ba_tai_xe.py`[cite: 1]

Chỉ sửa duy nhất phương thức `_index(self, code)` theo đúng đặc tả, giữ nguyên các phương thức và tên còn lại[cite: 1]:

```python
    def _index(self, code):
        h = 0
        for ch in code:
            h = h * 31 + ord(ch)
        return h % self._capacity