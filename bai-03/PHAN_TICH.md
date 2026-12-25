# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch theo tiêu chí (menu phụ) | `crit` (`str`: `"1"`, `"2"`, `"3"`) | In 6 suất theo thứ tự tương ứng dạng `<stt>. <mã> \| <giờ> \| P<phòng> \| <phim> \| <ghế> ghế`; không sửa lịch gốc | Nhập ngoài `1, 2, 3` (vd `5`, chữ, rỗng): `Lỗi: Tiêu chí phải là 1, 2 hoặc 3` |
| 2. Đặt vé | `code` (`str`), `seats_text` (`str`) | `Đã đặt vé suất <MÃ>, còn <n> ghế` (mã không phân biệt hoa thường) | Mã không có: `Lỗi: Không có suất <MÃ>`; Suất 0 ghế: `Lỗi: Suất <MÃ> đã hết vé`; Số vé `<= 0`, `> ghế trống`, thập phân, chữ, rỗng: `Lỗi: Số vé phải từ 1 đến <ghế trống>` |
| 3. Xem suất còn vé | Chọn `"3"` (`str`) | In các suất có `ghế trống > 0` xếp theo tiêu chí `"1"` (giờ tăng, phòng tăng) | Không còn suất nào còn ghế: `Không còn suất nào còn vé.` |
| 4. Thoát | Chọn `"4"` (`str`) | `Tạm biệt!` và thoát vòng lặp | Nhập ngoài `1..4`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

```text
Khởi tạo shows = make_shows() (6 suất theo thứ tự lên lịch)

Lặp vô hạn:
  1. Gọi show_menu() in menu 1-4
  2. Đọc choice = input("Chọn chức năng (1-4): ").strip()
  3. Nếu choice == "1":
       In menu phụ (1. Theo giờ chiếu, 2. Nhiều ghế trống nhất, 3. Theo tên phim)
       Đọc crit; gọi show_rows(sort_shows(shows, crit))
       (Nếu ValueError -> in "Lỗi: <thông báo>")
     Ngược lại nếu choice == "2":
       Đọc code, seats_text
       Gọi book(shows, code, seats_text) -> in "Đã đặt vé suất <mã>, còn <n> ghế"
       (Nếu ValueError -> in "Lỗi: <thông báo>")
     Ngược lại nếu choice == "3":
       Gọi open_shows = still_open(shows); nếu rỗng báo hết vé, ngược lại gọi show_rows(open_shows)
     Ngược lại nếu choice == "4":
       In "Tạm biệt!" và break
     Ngược lại:
       In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4."
```

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

Với mỗi suất `s = [mã, phim, giờ, phòng, ghế_trống]` (`s[0]..s[4]`):

| Tiêu chí | Khóa tuple | Ý nghĩa |
|---|---|---|
| `"1"` (Theo giờ chiếu) | `(s[2], s[3])` | `s[2]` (giờ `"HH:MM"`) tăng dần; cùng giờ thì `s[3]` (số phòng) tăng dần |
| `"2"` (Nhiều ghế trống nhất) | `(-s[4], s[2], s[3])` | `-s[4]` tăng dần (= ghế trống giảm dần); cùng ghế thì `s[2]` (giờ) tăng dần; cùng giờ thì `s[3]` (phòng) tăng dần |
| `"3"` (Theo tên phim) | `(s[1], s[2])` | `s[1]` (tên phim) tăng dần A–Z; cùng phim thì `s[2]` (giờ) tăng dần |

**Cách Python so sánh hai tuple:** Python so sánh từng cặp phần tử **từ trái sang phải** (từ phần tử chỉ số `0` trở đi). Ngay tại vị trí đầu tiên mà hai phần tử khác nhau, kết quả so sánh của vị trí đó quyết định thứ tự hai tuple; nếu bằng nhau mới xét tiếp phần tử kế tiếp.

**Chạy tay tiêu chí 2 (`(-s[4], s[2], s[3])`) trên 6 suất mẫu:**

| Suất (thứ tự lên lịch) | Khóa `(-ghế, giờ, phòng)` | Thứ tự sau khi xếp tăng dần theo khóa |
|---|---|---|
| `S01` (`Lật Mặt 8`, `19:30`, `P3`, `42`) | `(-42, "19:30", 3)` | `5` |
| `S02` (`Doraemon`, `09:15`, `P1`, `120`) | `(-120, "09:15", 1)` | `1` (`-120` nhỏ nhất) |
| `S03` (`Lật Mặt 8`, `09:15`, `P2`, `42`) | `(-42, "09:15", 2)` | `3` (cùng `-42`, `"09:15" < "19:30"`) |
| `S04` (`Mai`, `21:50`, `P1`, `0`) | `(0, "21:50", 1)` | `6` (`0` lớn nhất) |
| `S05` (`Doraemon`, `14:00`, `P2`, `80`) | `(-80, "14:00", 2)` | `2` |
| `S06` (`Mai`, `19:30`, `P1`, `42`) | `(-42, "19:30", 1)` | `4` (cùng `-42`, `"19:30"`, `1 < 3`) |

Kết quả đúng của tiêu chí 2: **`S02, S05, S03, S06, S01, S04`**.

## 4. Vì sao reverse=True sai

- Nếu dùng khóa `(s[4], s[2], s[3])` kèm `reverse=True`, tham số `reverse=True` đảo ngược **toàn bộ** phép so sánh trên cả 3 thành phần của tuple (ghế trống giảm, giờ cũng giảm, phòng cũng giảm).
- Ở nhóm cùng **42 ghế** (`S03`, `S06`, `S01`), thứ tự bị đảo ngược thành:
  **`S01` (`19:30`, `P3`) → `S06` (`19:30`, `P1`) → `S03` (`09:15`, `P2`)**
  (giờ muộn `19:30` đứng trước giờ sớm `09:15`, và cùng `19:30` thì `P3` đứng trước `P1`), sai hoàn toàn so với thứ tự đúng `S03 → S06 → S01`.

## 5. Big-O, sorted và list.sort()

- **Độ phức tạp của `sort_shows` (dùng `sorted()` — thuật toán Timsort)** trên $n$ suất:
  - **Thời gian:** **$O(n \log n)$** trong trường hợp trung bình/xấu nhất (và $O(n)$ nếu dữ liệu gần như đã xếp sẵn). Nhờ vậy 20.000 suất xếp xong rất nhanh (dưới 2 giây).
  - **Bộ nhớ phụ:** **$O(n)$** (tạo list mới chứa $n$ phần tử và bộ nhớ phụ khi trộn).
- **Vì sao `sorted(shows, ...)` trả list mới còn `shows.sort(...)` trả `None`?**
  - `sorted(iterable, ...)` là hàm dựng sẵn hoạt động với mọi đối tượng lặp được (list, tuple, set...), tạo và **trả về một list mới**, giữ nguyên dữ liệu gốc.
  - `list.sort(...)` là phương thức chỉ có trên `list`, dùng để **sắp xếp trực tiếp tại chỗ (in-place)** và sửa đổi chính `list` đó; trong Python các phương thức biến đổi tại chỗ quy ước trả về **`None`** để tránh hiểu nhầm rằng nó tạo ra bản sao mới.
