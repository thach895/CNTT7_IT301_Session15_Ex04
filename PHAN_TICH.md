# Phân tích lỗi: báo cáo số phép so sánh

## 1. Mỗi dòng dem += 1 đang đếm gì

| Hàm | Vị trí bộ đếm | Thực ra đếm |
|---|---|---|
| `selection_sort_dem` | Đặt ngoài vòng `for j`, ngay trước lệnh đổi chỗ `a[i], a[min_index]` (dòng 10) | Số lượt của vòng ngoài (`n - 1` lượt chọn phần tử nhỏ nhất), không phải số phép so sánh `a[j] < a[min_index]` |
| `bubble_sort_dem` | Đặt bên trong khối `if a[j] > a[j + 1]:` (dòng 23) | Số lần đổi chỗ hai phần tử kề nhau (bỏ qua mọi lần so sánh mà không đổi chỗ) |
| `insertion_sort_dem` | Đặt bên trong thân vòng `while j >= 0 and a[j] > key:` (dòng 38) | Số lần dịch phần tử sang phải (bỏ qua phép so sánh `a[j] > key` cho kết quả sai làm vòng `while` dừng lại) |

## 2. Selection trên list đã xếp

Xét list 5 phần tử `[12, 18, 25, 31, 40]` (`n = 5`):
- Lượt `i = 0`: vòng `for j in range(1, 5)` chạy **4 lần** (`j = 1, 2, 3, 4`).
- Lượt `i = 1`: vòng `for j in range(2, 5)` chạy **3 lần** (`j = 2, 3, 4`).
- Lượt `i = 2`: vòng `for j in range(3, 5)` chạy **2 lần** (`j = 3, 4`).
- Lượt `i = 3`: vòng `for j in range(4, 5)` chạy **1 lần** (`j = 4`).

Tổng số phép so sánh thật là `4 + 3 + 2 + 1 = 10` (bằng công thức `n(n - 1)/2 = 5 * 4 / 2 = 10`). Mã cũ chỉ tăng `dem` một lần mỗi lượt `i` nên luôn báo `4`.

## 3. Bubble trên list gần xếp xong

Chạy tay `bubble_sort_dem` trên `[12, 25, 18, 31, 40]`:
- **Lượt `i = 0`** (`j` chạy `0, 1, 2, 3`):
  - `j = 0`: so `(12, 25)` -> không đổi chỗ.
  - `j = 1`: so `(25, 18)` -> **đổi chỗ**, list thành `[12, 18, 25, 31, 40]`, `swapped = True`.
  - `j = 2`: so `(25, 31)` -> không đổi chỗ.
  - `j = 3`: so `(31, 40)` -> không đổi chỗ.
  - (Lượt này có **4** phép so sánh, **1** lần đổi chỗ.)
- **Lượt `i = 1`** (`j` chạy `0, 1, 2`):
  - `j = 0`: so `(12, 18)` -> không đổi chỗ.
  - `j = 1`: so `(18, 25)` -> không đổi chỗ.
  - `j = 2`: so `(25, 31)` -> không đổi chỗ.
  - `swapped == False` -> dừng sớm bằng `break`.
  - (Lượt này có **3** phép so sánh, **0** lần đổi chỗ.)

Kết luận: số phép so sánh thật là **7** (`4 + 3`), trong khi mã hiện tại chỉ báo **1** (do chỉ đếm duy nhất 1 lần đổi chỗ `(25, 18)`).

## 4. Insertion trên list gần xếp xong

Chạy tay `insertion_sort_dem` trên `[12, 25, 18, 31, 40]`:
- **Lượt `i = 1` (`key = 25`, `j = 0`)**: so `12 > 25` -> sai. Vòng dịch dừng vì điều kiện dữ liệu `a[j] <= key`. Lần so làm vòng dừng **không** được mã cũ đếm (thật: 1, mã cũ: 0).
- **Lượt `i = 2` (`key = 18`, `j = 1`)**:
  - `j = 1`: so `25 > 18` -> đúng, dịch `25` sang phải, `j = 0`.
  - `j = 0`: so `12 > 18` -> sai. Vòng dịch dừng vì `a[j] <= key`. List thành `[12, 18, 25, 31, 40]`.
  - Lần so làm vòng dừng (`12 > 18`) **không** được mã cũ đếm (thật: 2, mã cũ: 1).
- **Lượt `i = 3` (`key = 31`, `j = 2`)**: so `25 > 31` -> sai. Dừng vì `a[j] <= key`. Lần so này **không** được mã cũ đếm (thật: 1, mã cũ: 0).
- **Lượt `i = 4` (`key = 40`, `j = 3`)**: so `31 > 40` -> sai. Dừng vì `a[j] <= key`. Lần so này **không** được mã cũ đếm (thật: 1, mã cũ: 0).

Tổng cộng: thật là `1 + 2 + 1 + 1 = 5` phép so sánh; mã cũ chỉ đếm số lần dịch nên ra `1`.

## 5. Vì sao dòng xếp ngược trùng số đúng

Trên list xếp ngược hoàn toàn `[40, 31, 25, 18, 12]`:
- Với **Bubble sort**: mọi cặp kề nhau được so sánh đều sai thứ tự (`a[j] > a[j + 1]` luôn đúng), nên **mọi phép so sánh đều dẫn tới đổi chỗ**. Vì vậy số lần đổi chỗ tình cờ bằng đúng số phép so sánh (`10`).
- Với **Insertion sort**: ở mọi lượt `i`, `key` nhỏ hơn toàn bộ phần tử đứng trước nên điều kiện `a[j] > key` luôn đúng cho đến khi `j` giảm về `-1` (vòng `while` chỉ dừng do `j < 0`, không hề có lần so `a[j] <= key` nào). Do đó số lần dịch tình cờ bằng đúng số phép so sánh (`1 + 2 + 3 + 4 = 10`).

## 6. Bảng sau khi sửa và thuật toán nên dùng

| Dữ liệu | Selection | Bubble | Insertion | Thuật toán nên dùng |
|---|---:|---:|---:|---|
| đã xếp | 10 | 4 | 4 | **Insertion sort** (hoặc Bubble sort có cờ): cả hai đều chỉ tốn `n - 1` phép so sánh, nhưng Insertion sort gọn hơn khi dữ liệu có thể lệch nhẹ |
| gần xếp xong | 10 | 7 | 5 | **Insertion sort**: tốn ít phép so sánh nhất (`5` so với `7` và `10`), độ phức tạp gần `O(n)` |
| xáo trộn | 10 | 9 | 8 | **Insertion sort** (trong 3 thuật toán cơ bản này tốn ít so sánh nhất cho list nhỏ; với list lớn thực tế nên dùng `sorted()` / Merge sort `O(n log n)`) |
| xếp ngược | 10 | 10 | 10 | Cả ba đều `n(n - 1)/2` phép so sánh; nếu bắt buộc chọn trong 3 thuật toán thì **Selection sort** lợi thế vì chỉ đổi chỗ tối đa `n - 1` lần (tốt nhất trong thực tế là đảo ngược list trong `O(n)` hoặc dùng `sorted()`) |

## 7. Đếm thêm j >= 0

Trong `insertion_sort_dem`:
- Mỗi lần vào thân vòng lặp để so sánh `a[j] > key`, điều kiện `j >= 0` đều được kiểm tra đúng 1 lần (cho kết quả đúng). Ngoài ra, ở các lượt mà `key` đi tới tận đầu mảng (`j` giảm thành `-1`), `j >= 0` được kiểm tra thêm 1 lần nữa (cho kết quả sai để thoát vòng).
- Cụ thể:
  - **List đã xếp**: có `n - 1` phép so `a[j] > key` và `n - 1` lần kiểm tra `j >= 0` -> tổng tăng gấp đôi từ `n - 1` lên `2(n - 1)`.
  - **List xếp ngược**: có `n(n - 1)/2` phép so `a[j] > key` và `(2 + 3 + ... + n) = n(n + 1)/2 - 1` lần kiểm tra `j >= 0` -> tổng thành `n^2 - 1` (gần gấp đôi `n(n - 1)/2`).
- **Kết luận "gấp đôi `n` thì số đếm gấp bao nhiêu lần" không đổi**:
  - Với list đã xếp, `2(n - 1)` vẫn bậc tuyến tính `O(n)` -> gấp đôi `n` thì số đếm vẫn tăng khoảng **2 lần**.
  - Với list xếp ngược, `n^2 - 1` vẫn bậc bình phương `O(n^2)` -> gấp đôi `n` thì số đếm vẫn tăng khoảng **4 lần**.

## 8. Bộ dữ liệu thử

| Dữ liệu | Selection | Bubble | Insertion |
|---|---:|---:|---:|
| `[]` (list rỗng) | 0 | 0 | 0 |
| `[7]` (một phần tử) | 0 | 0 | 0 |
| `list(range(100))` (100 phần tử đã xếp) | 4950 | 99 | 99 |
| `list(range(100, 0, -1))` (100 phần tử xếp ngược) | 4950 | 4950 | 4950 |
