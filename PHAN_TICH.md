# Phân tích lỗi: chồng thùng hàng trên kệ

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | _items sau thao tác | Trả về |
|---|---|---|
| `push("TH01")` | `['TH01']` | `None` |
| `push("TH02")` | `['TH01', 'TH02']` | `None` |
| `push("TH03")` | `['TH01', 'TH02', 'TH03']` | `None` |
| `peek()` | `['TH01', 'TH02', 'TH03']` | `'TH01'` |
| `pop()` | `['TH02', 'TH03']` | `'TH01'` |
| `size()` / `peek()` | `['TH02', 'TH03']` | `2` / `'TH02'` |
| `pop()`, `pop()` | `[]` | `'TH02'`, `'TH03'` (`is_empty()` -> `True`) |
| `peek()` (trên chồng rỗng) | `[]` | Lỗi `IndexError: list index out of range` |

Trong mã hiện tại, phần tử ở chỉ số `0` (đáy chồng — thùng đặt vào đầu tiên `TH01`) bị coi là "trên cùng".

## 2. Đỉnh ở đầu hay cuối list; push và pop

- Mã hiện tại làm việc ở **hai đầu khác nhau**: `push` gọi `append` (thêm vào **cuối list**), trong khi `pop` (`pop(0)`) và `peek` (`_items[0]`) lại thao tác ở **đầu list**.
- Vì hai thao tác ở hai đầu đối lập nên cho kết quả vào trước ra trước (FIFO), sai với ngăn xếp.
- Để có "vào sau, ra trước" (LIFO), cả `push`, `pop` và `peek` phải thao tác ở **cùng một đầu** (đều ở **cuối list**), để phần tử mới đặt vào nằm ngay ở vị trí sẽ được lấy ra đầu tiên.

## 3. Số tham chiếu dịch; Big-O trước và sau khi sửa

- **Trước khi sửa (`pop(0)`):** Khi chồng đang có `k` thùng, `pop(0)` phải dịch trái **`k - 1` tham chiếu**. Khi lấy hết `n` thùng (`k = n, n - 1, ..., 1`), tổng số tham chiếu bị dịch là `n * (n - 1) / 2` (với `100.000` thùng là gần 5 tỷ lần dịch).
- **Sau khi sửa (`pop()`):** Không dịch tham chiếu nào (`0` tham chiếu mỗi lần lấy).

| Thao tác | Trước khi sửa (`pop(0)`) | Sau khi sửa (`pop()`) |
|---|---|---|
| Một lần `push` | `O(1)` khấu hao | `O(1)` khấu hao |
| Một lần `pop` | `O(n)` | `O(1)` |
| Lấy hết `n` thùng | `O(n^2)` | `O(n)` |

## 4. peek trên chồng rỗng

- `peek()` trong mã hiện tại truy cập thẳng `self._items[0]` mà không kiểm tra `self.is_empty()`, nên khi chồng rỗng Python tự ném `IndexError: list index out of range`.
- Sửa theo đặc tả: kiểm tra rỗng trước khi trả về phần tử cuối:

```python
    def peek(self):
        if self.is_empty():
            raise IndexError("ngăn xếp rỗng")
        return self._items[-1]
```

## 5. Các thứ tự lấy ra có thể với 3 thùng

Với 3 thùng `TH01`, `TH02`, `TH03` được xếp vào lần lượt (có thể xếp và lấy xen kẽ), có **5** thứ tự lấy ra có thể xảy ra:
1. `TH03, TH02, TH01` (`push 1, push 2, push 3, pop, pop, pop`)
2. `TH02, TH03, TH01` (`push 1, push 2, pop, push 3, pop, pop`)
3. `TH02, TH01, TH03` (`push 1, push 2, pop, pop, push 3, pop`)
4. `TH01, TH03, TH02` (`push 1, pop, push 2, push 3, pop, pop`)
5. `TH01, TH02, TH03` (`push 1, pop, push 2, pop, push 3, pop`)

- Thứ tự **`TH01, TH02, TH03` có xảy ra được** khi nhân viên đặt một thùng rồi lấy ngay thùng đó trước khi đặt thùng tiếp theo. (Chỉ thứ tự `TH03, TH01, TH02` là không thể xảy ra.)

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chồng rỗng: `s = BoxStack(); s.pop()` | Báo `IndexError("ngăn xếp rỗng")` | Báo `IndexError("ngăn xếp rỗng")` |
| Chồng 1 thùng: `push("TH01")`, `peek()`, `pop()`, `is_empty()` | `'TH01'`, `'TH01'`, `True` | `'TH01'`, `'TH01'`, `True` |
| `push` sau khi đã `pop`: `push("A")`, `push("B")`, `pop()`, `push("C")`, `peek()` | `'B'`, rồi `'C'`, lấy tiếp ra `'C'`, `'A'` | `'B'`, `'C'`, `'C'`, `'A'` |
| `peek` liên tiếp 2 lần: `push("X")`, `push("Y")`, `peek()`, `peek()`, `size()` | `'Y'`, `'Y'`, `2` (không làm mất phần tử) | `'Y'`, `'Y'`, `2` |

## 7. Nếu đổi sang chuỗi nút (Linked List)

- Nên đặt đỉnh ở **`head`**: trên danh sách liên kết đơn, thêm nút mới trước `head` (`push`) và gỡ/xem nút tại `head` (`pop`, `peek`) đều chỉ mất **`O(1)`** (nếu đặt đỉnh ở `tail`, dù `push` mất `O(1)` nhưng `pop` phải tìm nút đứng trước `tail` nên tốn `O(n)`).
- **Máy quét có phải sửa gì không:** **Không.** Nhờ đóng gói theo kiểu dữ liệu trừu tượng (ADT) với cùng các phương thức `push`, `pop`, `peek`, `is_empty`, `size` và ngoại lệ `IndexError("ngăn xếp rỗng")`, mã trên máy quét vẫn chạy bình thường mà không cần thay đổi.
