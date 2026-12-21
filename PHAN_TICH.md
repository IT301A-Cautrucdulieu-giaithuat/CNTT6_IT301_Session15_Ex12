# Phân tích và thiết kế: công cụ đo số phép so sánh

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `make_data` | `kind: str`, `n: int`, `seed: int = 15` | `list[int]` gồm `n` giá trị khác nhau thuộc loại `kind` (`xáo trộn`, `gần xếp xong`, `đã xếp`, `xếp ngược`). | **Bẫy 1 (lặp lại):** cùng `(kind, n, seed)` luôn trả về cùng một list. **Bẫy 3 (tên sai):** ném `ValueError("Loại dữ liệu không hợp lệ: <loại>")`. **Bẫy 5 (`n < 2`):** `n = 0` trả về `[]`; `n = 1` trả về list 1 phần tử và loại `gần xếp xong` không đổi chỗ (tránh gọi `randrange(0)`). |
| `count` | `algorithm: str`, `data: list` | `int` — số phép so sánh hai phần tử (tính cả lần so không đổi chỗ và lần so làm vòng dịch dừng). | **Bẫy 2 (không sửa dữ liệu):** xếp trên bản chép `data[:]`, list gốc giữ nguyên. **Bẫy 3 (tên sai):** ném `ValueError("Thuật toán không hợp lệ: <tên>")`. **Bẫy 5 (rỗng / 1 phần tử):** trả về `0`. |
| `growth` | `algorithm: str`, `kind: str`, `n: int` | `str` dạng `"<c1> -> <c2> (×<tỉ_lệ>)"`, với `<tỉ_lệ>` làm tròn 2 chữ số thập phân (dấu `×`). | **Bẫy 1 (lặp lại):** dùng `seed = 15` mặc định cho cả `n` và `2n`. **Bẫy 3 (tên sai):** khi `n >= 2`, ném `ValueError` từ `count` hoặc `make_data`. **Bẫy 5 (`n < 2`):** trả về `"Không đủ dữ liệu"`, tránh chia cho `0`. |
| `recommend` | `n: int` | `list[str]` gồm 4 dòng theo thứ tự `xáo trộn`, `gần xếp xong`, `đã xếp`, `xếp ngược`; dạng `"<loại>: <s1> / <s2> / <s3> -> <gợi_ý>"`. | **Bẫy 1 & 2:** tạo 1 list cho mỗi loại rồi truyền bản chép cho cả 3 thuật toán. **Bẫy 4 (hòa):** nối tên các thuật toán cùng nhỏ nhất bằng `" hoặc "` theo thứ tự `Selection`, `Bubble`, `Insertion`; cả 3 bằng nhau ghi `"như nhau"`. **Bẫy 5 (`n < 2`):** cả 3 số đếm bằng `0`, gợi ý `"như nhau"`. |

## 2. Quy trình đo từng bước và hàm tương ứng

| Bước | Nội dung | Hàm / thành phần trong `phong_do.py` |
|---|---|---|
| **B1** | Chọn phép toán đại diện để đếm (phép so sánh hai phần tử, không phụ thuộc cấu hình máy). | Quy ước trong `count` và ba hàm đếm phụ. |
| **B2** | Cài bộ đếm `dem += 1` ngay trên lệnh `if` so sánh (riêng Insertion sort tách `while j >= 0:` và `if arr[j] > key:` để đếm cả lần so làm vòng dừng). | `_selection_count`, `_bubble_count`, `_insertion_count` (gọi qua `count`). |
| **B3** | Tạo đủ 4 bộ dữ liệu chuẩn có thể lặp lại (`xáo trộn`, `gần xếp xong`, `đã xếp`, `xếp ngược`). | `make_data(kind, n, seed=15)`. |
| **B4** | Chạy cả 3 thuật toán trên cùng đầu vào (mỗi lần đo dùng bản chép riêng `data[:]`). | `count(algorithm, data)` (được gọi trong `growth` và `recommend`). |
| **B5** | Kiểm tra tốc độ tăng số phép so sánh khi tăng kích thước dữ liệu từ `n` lên `2n`. | `growth(algorithm, kind, n)`. |
| **B6** | Tổng hợp kết quả 4 loại dữ liệu và đưa ra gợi ý thuật toán. | `recommend(n)`. |

## 3. Hạt giống riêng và bản chép

- **Vì sao `make_data` dùng `random.Random(seed)` riêng thay vì `random.sample` trực tiếp?**
  Gọi `random.sample` trực tiếp phụ thuộc vào trạng thái ngẫu nhiên toàn cục của module `random`. Nếu trước đó có đoạn mã khác gọi hàm ngẫu nhiên, dữ liệu sinh ra sẽ thay đổi và không lặp lại được. Dùng đối tượng `random.Random(seed)` riêng (và `random.Random(seed + 1)` riêng khi đổi chỗ 5 cặp kề nhau cho `gần xếp xong`) giúp tách biệt hoàn toàn, đảm bảo cùng `(kind, n, seed)` luôn tạo ra cùng một list và khớp đúng số liệu bài học Lesson 04.
- **Vì sao `count` phải xếp trên bản chép `data[:]`?**
  Ba thuật toán đều sửa trực tiếp trên list truyền vào. Nếu không sao chép:
  1. List dữ liệu thật do người dùng truyền vào bị thay đổi thứ tự.
  2. Khi gọi đo 3 thuật toán liên tiếp trên cùng `data`, thuật toán đầu tiên sẽ làm `data` tăng dần sẵn, khiến hai thuật toán sau chỉ chạy trên dữ liệu đã xếp thay vì dữ liệu gốc, làm phép đo mất công bằng.

## 4. Chạy tay count trên [13, 10, 14]

**Selection sort (`_selection_count`):**
- Lượt `i = 0` (`min_index = 0`):
  1. `j = 1`: so `arr[1] = 10 < arr[0] = 13` → Đúng (cập nhật `min_index = 1`).
  2. `j = 2`: so `arr[2] = 14 < arr[1] = 10` → Sai.
  - Cuối lượt đổi `arr[0]` và `arr[1]` → `[10, 13, 14]`.
- Lượt `i = 1` (`min_index = 1`):
  3. `j = 2`: so `arr[2] = 14 < arr[1] = 13` → Sai.
  - Cuối lượt đổi `arr[1]` và `arr[1]` → `[10, 13, 14]`.
- **Tổng số phép so sánh:** `3`.

**Bubble sort có cờ dừng sớm (`_bubble_count`):**
- Lượt `i = 0` (`swapped = False`):
  1. `j = 0`: so `arr[0] = 13 > arr[1] = 10` → Đúng (đổi chỗ → `[10, 13, 14]`, `swapped = True`).
  2. `j = 1`: so `arr[1] = 13 > arr[2] = 14` → Sai (giữ nguyên).
  - Cuối lượt `swapped = True` nên tiếp tục.
- Lượt `i = 1` (`swapped = False`):
  3. `j = 0`: so `arr[0] = 10 > arr[1] = 13` → Sai (giữ nguyên).
  - Cuối lượt `swapped = False` → `break`.
- **Tổng số phép so sánh:** `3`.

**Insertion sort (`_insertion_count`):**
- Lượt `i = 1` (`key = 10`, `j = 0`):
  1. `j = 0`: so `arr[0] = 13 > key = 10` → Đúng (dịch `arr[1] = 13` → `[13, 13, 14]`, giảm `j = -1`).
  - Vòng `while j >= 0:` dừng; gán `arr[0] = 10` → `[10, 13, 14]`.
- Lượt `i = 2` (`key = 14`, `j = 1`):
  2. `j = 1`: so `arr[1] = 13 > key = 14` → Sai (`break`).
  - Gán `arr[2] = 14` → `[10, 13, 14]`.
- **Tổng số phép so sánh:** `2`.

## 5. Kết luận gửi nhóm

Từ kết quả `recommend(100)`:
- **Xáo trộn:** `4950 / 4830 / 2388` → chọn **Insertion** (ít hơn khoảng một nửa so với Selection và Bubble).
- **Gần xếp xong:** `4950 / 294 / 104` → chọn **Insertion** (dừng cục bộ ngay khi gặp phần tử `<= key`).
- **Đã xếp:** `4950 / 99 / 99` → chọn **Bubble hoặc Insertion** (cả hai dừng sớm sau `n - 1` phép so sánh; Selection không dừng sớm).
- **Xếp ngược:** `4950 / 4950 / 4950` → **như nhau** (cả ba đều rơi vào trường hợp xấu nhất).

Từ hai dòng `growth`:
- **`Insertion, gần xếp xong: 104 -> 204 (×1.96)`:** khi `n` gấp đôi, số phép so sánh tăng gần **2 lần** (`≈ ×2`), dấu hiệu của độ phức tạp tuyến tính **O(n)**.
- **`Selection, đã xếp: 4950 -> 19900 (×4.02)`:** khi `n` gấp đôi, số phép so sánh tăng gần **4 lần** (`≈ ×4`), dấu hiệu của độ phức tạp bậc hai **O(n²)**.

**Khuyến nghị:** Trong ba thuật toán cơ bản này, ưu tiên **Insertion sort** cho dữ liệu xáo trộn nhỏ, gần xếp xong hoặc đã xếp sẵn. Tuy nhiên cả ba đều có trường hợp xấu nhất là O(n²), nên với dữ liệu sản phẩm rất lớn trong hệ thống thực tế cần dùng thuật toán O(n log n) (như `sorted()` của Python).

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| **Bẫy 1 (lặp lại):** gọi `make_data("xáo trộn", 5)` hai lần | Hai lần trả về cùng list `[988, 213, 11, 533, 753]` | `[988, 213, 11, 533, 753]`, bằng nhau (`True`) |
| **Bẫy 2 (không sửa data):** `data = make_data("xáo trộn", 5)`, gọi `count("bubble", data)` | Số đếm `9`, `data` giữ nguyên `[988, 213, 11, 533, 753]` | `9`, `data` giữ nguyên `[988, 213, 11, 533, 753]` |
| **Bẫy 2 (đo liên tiếp):** `[count(a, d) for a in ("selection", "bubble", "insertion")]` với `d = make_data("xáo trộn", 100)` | `[4950, 4830, 2388]`, `d` giữ nguyên | `[4950, 4830, 2388]`, `d` giữ nguyên |
| **Bẫy 3 (tên thuật toán sai):** `count("heap", [3, 1, 2])` | `ValueError: Thuật toán không hợp lệ: heap` | `ValueError: Thuật toán không hợp lệ: heap` |
| **Bẫy 3 (loại dữ liệu sai):** `make_data("ngẫu nhiên", 5)` | `ValueError: Loại dữ liệu không hợp lệ: ngẫu nhiên` | `ValueError: Loại dữ liệu không hợp lệ: ngẫu nhiên` |
| **Bẫy 4 (hòa):** `recommend(100)` ở dòng `đã xếp` và `xếp ngược` | `đã xếp: 4950 / 99 / 99 -> Bubble hoặc Insertion`; `xếp ngược: 4950 / 4950 / 4950 -> như nhau` | Khớp đúng cả 2 dòng |
| **Bẫy 5 (rỗng / 1 phần tử):** `count("insertion", [])` và `count("bubble", [7])` | `0` và `0` | `0` và `0` |
| **Bẫy 5 (`n < 2` trong `growth`):** `growth("bubble", "xáo trộn", 1)` | `"Không đủ dữ liệu"` (không chia cho `0`) | `"Không đủ dữ liệu"` |

## 7. Độ phức tạp

- **`count("selection", data)`:** tốt nhất **O(n²)**, xấu nhất **O(n²)** — luôn thực hiện đúng `n(n - 1) / 2` phép so sánh vì không có cơ chế dừng sớm.
- **`count("bubble", data)` (có cờ `swapped`):** tốt nhất **O(n)** (`n - 1` phép so sánh khi đã tăng dần), xấu nhất **O(n²)** (`n(n - 1) / 2` phép so sánh khi xếp ngược).
- **`count("insertion", data)`:** tốt nhất **O(n)** (`n - 1` phép so sánh khi đã tăng dần), xấu nhất **O(n²)** (`n(n - 1) / 2` phép so sánh khi xếp ngược).
  *(Chi phí tạo bản chép `data[:]` là O(n), không làm thay đổi bậc Big-O của cả ba thuật toán.)*
- **`recommend(n)`:** **O(n²)** — lặp cố định 4 loại dữ liệu; ở mỗi loại, `_sort_copy` trong `make_data` tốn tối đa O(n²) và 3 lời gọi `count` bị chi phối bởi các lượt đo O(n²) (Selection sort trên mọi loại dữ liệu và cả ba thuật toán trên `xếp ngược`).