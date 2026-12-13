# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Sau 3 lần `enqueue` (`TK101`, `TK102`, `TK103`) với mã cũ (thiếu `self.tail = node` ở nhánh `else`):

- `head` -> `[TK101]` -> `[TK103]` -> `None`
- `tail` -> `[TK103]` (nút `TK103` trỏ tới `None`)
- Nút `[TK102]` nằm "mồ côi" trong bộ nhớ (chỉ có biến cục bộ `node` ở lần `enqueue("TK102")` từng trỏ tới nó; sau khi hàm kết thúc thì không còn tham chiếu nào giữ nó).

**Vì sao `TK102` bị mất?**
Ở lần `enqueue("TK102")`, `self.tail` đang trỏ tới `[TK101]`, nên câu lệnh `self.tail.next = node` nối `[TK101].next = [TK102]`, **nhưng mã thiếu `self.tail = node`**. Do đó `self.tail` vẫn giữ nguyên ở `[TK101]`. Đến lần `enqueue("TK103")`, `self.tail.next = node` ghi đè `TK101.next` từ `[TK102]` sang `[TK103]`, làm đứt liên kết tới `[TK102]` và khiến `TK102` biến mất khỏi chuỗi nút.

---

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

- **Sửa `enqueue`**: Trong nhánh `else`, sau khi gắn `self.tail.next = node`, cần cập nhật `self.tail = node` để `tail` luôn trỏ tới nút cuối cùng mới thêm vào.
- **Vì sao sau khi sửa `enqueue`, `peek()` lại trả sai đơn?**
  Trong mã cũ, `peek()` viết `return self.tail.value` thay vì `return self.head.value`. Hàng đợi vào ở `tail` (cuối hàng) và ra ở `head` (đầu hàng), nên đơn sẽ được đóng gói tiếp theo phải nằm ở `head`. Khi chỉ có 1 phần tử (`head` và `tail` cùng trỏ 1 nút) thì `tail.value` trùng `head.value` nên khó nhận ra; nhưng khi có từ 2 phần tử trở lên, `peek()` trả về đơn ở cuối hàng (đơn vừa vào) thay vì đơn ở đầu hàng.
- **Sửa `peek`**: Đổi `return self.tail.value` thành `return self.head.value`.

---

## 3. Hàng rỗng rồi thêm 2 đơn

Giả sử đã sửa `enqueue` và `peek`, nhưng **chưa sửa `dequeue`** (chưa đưa `self.tail = None` khi `self.head` trở thành `None`). Chạy tay đoạn `enqueue("TK104")`, `enqueue("TK105")` sau khi đã `dequeue` hết `TK101`, `TK102`, `TK103`:

| Bước | head | tail | Chuỗi nút |
|---|---|---|---|
| Sau `dequeue` lấy `TK103` (hàng rỗng về mặt `head` và `_size=0`) | `None` | `[TK103]` (vẫn trỏ nút cũ!) | Không có nút nào thuộc hàng (`head` là `None`) |
| Sau `enqueue("TK104")` | `[TK104]` | `[TK104]` | `head` -> `[TK104]` -> `None` (`tail` -> `[TK104]`) |
| Sau `enqueue("TK105")` | `[TK104]` | `[TK105]` | `head` -> `[TK104]` -> `[TK105]` -> `None` (`tail` -> `[TK105]`) |

*(Lưu ý: nếu `dequeue` chưa sửa thì ở lần `enqueue("TK104")` khi hàng vừa rỗng, nếu `enqueue` kiểm tra `self.tail is None` sẽ thấy `self.tail` vẫn là `[TK103]` nên gắn `[TK104]` vào `TK103.next` trong khi `self.head` vẫn là `None` — khiến `dequeue()` báo rỗng dù có đơn!)*

**Lần `enqueue("TK104")` gắn nút vào đâu?**
Nó gắn nút `[TK104]` vào cuối chuỗi nút (thông qua `tail`) và cập nhật `tail` trỏ tới `[TK104]`; đồng thời vì hàng đang rỗng nên `head` cũng phải trỏ tới `[TK104]`.

---

## 4. Sửa dequeue; tail is None

- **Sửa `dequeue`**: Sau khi cập nhật `self.head = self.head.next` và `self._size -= 1`, kiểm tra `if self.head is None:` thì gán `self.tail = None`.
- **Vì sao `enqueue` dựa vào `tail is None` để nhận biết hàng rỗng?**
  Theo bất biến (invariant) của hàng đợi có `head` và `tail`: khi hàng có ít nhất 1 nút thì cả `head` và `tail` đều không phải `None`; khi hàng rỗng thì cả `head` và `tail` đều là `None`. Vì vậy `self.tail is None` (tương đương `self.head is None`) phản ánh hàng đang rỗng, giúp `enqueue` biết cần gán cả `self.head = node` và `self.tail = node`.

---

## 5. Big-O; nếu không có tail

| Thao tác | Độ phức tạp thời gian (có `tail`) |
|---|---|
| `enqueue(order)` | $O(1)$ |
| `dequeue()` | $O(1)$ |
| `peek()` | $O(1)$ |
| `size()` | $O(1)$ (nhờ lưu biến `_size`) |

- **Nếu không có `tail`**: `enqueue(order)` phải duyệt từ `head` đến nút cuối cùng của chuỗi nút để gắn nút mới vào sau, nên tốn **$O(n)$** (với $n$ là số phần tử hiện có trong hàng đợi).

---

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng 1 đơn: `enqueue("TK101")`, `peek()`, `size()`, `dequeue()`, `size()` | `peek()` -> `"TK101"`, `size()` -> `1`; `dequeue()` -> `"TK101"`, `size()` -> `0`, `tail is None` | Đúng như kỳ vọng |
| Lấy hết rồi thêm lại: thêm 1 đơn -> `dequeue()` -> thêm `"X"`, `"Y"` -> `dequeue()` hai lần | Lấy ra `"X"`, rồi `"Y"`, còn `0` đơn | Đúng như kỳ vọng |
| `peek()` khi rỗng: khởi tạo `PackingQueue()` mới rồi gọi `peek()` | Báo ngoại lệ `IndexError("hàng đợi rỗng")` | Đúng như kỳ vọng |
| Thêm xen kẽ lấy: `enqueue("A")`, `enqueue("B")`, `dequeue()` -> `"A"`, `enqueue("C")`, `dequeue()` -> `"B"`, `dequeue()` -> `"C"` | Thứ tự lấy ra đúng FIFO: `"A"`, `"B"`, `"C"`, còn `0` đơn | Đúng như kỳ vọng |

---

## 7. Vì sao test có sẵn kiểm tra `q.tail is None` ngay sau khi lấy hết, dù kết quả `dequeue` lúc đó vẫn đúng?

Vì khi chỉ lấy hết 1 phần tử đầu tiên (hoặc trong một số kịch bản chỉ kiểm tra giá trị trả về của `dequeue()`), giá trị `value` lấy từ `self.head.value` vẫn có thể đúng, nhưng nếu `dequeue()` quên đặt `self.tail = None` khi `self.head` thành `None`, `self.tail` sẽ bị "treo" trỏ vào nút đã bị loại khỏi hàng. Điều này làm sai lệch trạng thái nội bộ của cấu trúc dữ liệu và gây lỗi ở các thao tác `enqueue` tiếp theo khi hàng chuyển từ rỗng sang có phần tử. Kiểm tra `q.tail is None` giúp bắt sớm lỗi bất biến này ngay tại thời điểm hàng vừa rỗng.
