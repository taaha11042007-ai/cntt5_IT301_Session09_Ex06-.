# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Trong mã ban đầu, khi hàng đang có phần tử, `enqueue()` chỉ thực hiện `self.tail.next = node` mà không cập nhật `self.tail = node`.

Diễn biến:

- Sau `enqueue("TK101")`: `head` và `tail` cùng trỏ đến TK101.
- Sau `enqueue("TK102")`: TK102 được nối sau TK101, nhưng `tail` vẫn trỏ đến TK101.
- Sau `enqueue("TK103")`: `tail.next` vẫn là vị trí sau TK101 nên liên kết đến TK102 bị ghi đè bằng TK103.

Sơ đồ sau ba lần enqueue:

```text
head
 |
 v
TK101 ------> TK103 ------> None
 ^
 |
tail

TK102 bị mất khỏi chuỗi liên kết.
```

TK102 không còn được `head` đi tới vì lệnh thêm TK103 đã ghi đè liên kết `TK101.next`.

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

Trong nhánh hàng không rỗng, sau khi nối nút mới vào sau tail phải cập nhật tail sang nút mới.

Cách cài đặt đúng:

```python
def enqueue(self, order):
    node = Node(order)

    if self.tail is None:
        self.head = node
    else:
        self.tail.next = node

    self.tail = node
    self._size += 1
```

Sau khi sửa, `tail` luôn trỏ đến nút cuối cùng. Vì vậy, `peek()` dùng `self.tail.value` sẽ trả về đơn cuối hàng, không phải đơn đầu hàng.

FIFO yêu cầu lấy và xem đơn ở đầu hàng. Do đó `peek()` phải trả về `self.head.value`:

```python
def peek(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")
    return self.head.value
```

## 3. Hàng rỗng rồi thêm 2 đơn

Sau khi sửa enqueue và peek, ba đơn TK101, TK102, TK103 được nối đúng thứ tự. Mỗi lần dequeue lấy nút ở head.

Bảng diễn biến:

| Bước | head | tail | Chuỗi nút |
|---|---|---|---|
| Sau khi enqueue TK101, TK102, TK103 | TK101 | TK103 | TK101 → TK102 → TK103 → None |
| Dequeue TK101 | TK102 | TK103 | TK102 → TK103 → None |
| Dequeue TK102 | TK103 | TK103 | TK103 → None |
| Dequeue TK103, trước khi sửa dequeue | None | TK103 (cũ) | Không còn nút nào từ head truy cập được |
| Dequeue TK103, sau khi sửa dequeue | None | None | Hàng rỗng |
| Enqueue TK104 | TK104 | TK104 | TK104 → None |
| Enqueue TK105 | TK104 | TK105 | TK104 → TK105 → None |

Nếu tail vẫn trỏ đến TK103 sau khi hàng rỗng, `enqueue("TK104")` sẽ nối TK104 vào `TK103.next`, trong khi `head` vẫn là `None`. Nút TK104 vì thế không nằm trong chuỗi bắt đầu từ head và không thể dequeue được.

## 4. Sửa dequeue; tail is None

Sau khi chuyển head sang nút kế tiếp, cần kiểm tra nếu head trở thành `None` thì cập nhật tail cũng về `None`:

```python
def dequeue(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")

    value = self.head.value
    self.head = self.head.next

    if self.head is None:
        self.tail = None

    self._size -= 1
    return value
```

`enqueue()` dựa vào `tail is None` để nhận biết hàng rỗng vì theo quy ước của cấu trúc này, hàng rỗng phải có cả `head` và `tail` bằng `None`.

Khi hàng có phần tử, `tail` trỏ đến nút cuối cùng. Nhờ vậy, chương trình phân biệt được trường hợp thêm nút đầu tiên với trường hợp nối vào cuối hàng.

## 5. Big-O; nếu không có tail

| Thao tác | Big-O | Giải thích |
|---|---|---|
| enqueue() | O(1) | Nối trực tiếp nút mới sau tail và cập nhật tail. |
| dequeue() | O(1) | Lấy head và chuyển head sang nút kế tiếp. |
| peek() | O(1) | Đọc trực tiếp giá trị tại head. |
| size() | O(1) | Trả về biến đếm _size. |

Nếu không có `tail`, mỗi lần `enqueue()` phải duyệt từ `head` đến nút cuối cùng để nối nút mới. Vì vậy, `enqueue()` sẽ tốn O(n), với n là số nút hiện có trong hàng.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng có một đơn: enqueue A, peek, dequeue | peek() trả A; dequeue() trả A; size() bằng 0; head và tail đều None. | Đạt |
| Lấy hết rồi thêm lại: enqueue A, dequeue A, enqueue X, enqueue Y | Sau khi lấy A, head và tail đều None. Hai lần dequeue tiếp theo lần lượt trả X và Y. | Đạt |
| Peek khi rỗng: tạo hàng mới rồi gọi peek() | Phát sinh IndexError("hàng đợi rỗng"). | Đạt |
| Thêm xen kẽ lấy: enqueue A, enqueue B, dequeue, enqueue C | Lần dequeue trả A; peek() trả B; hai lần dequeue tiếp theo trả B rồi C; cuối cùng size bằng 0. | Đạt |

## 7. Vì sao test kiểm tra q.tail is None ngay sau khi lấy hết?

Sau khi dequeue phần tử cuối cùng, giá trị trả về vẫn có thể đúng vì hàm đã đọc được `head.value` trước khi cập nhật head.

Tuy nhiên, nếu chỉ cập nhật head mà quên cập nhật tail, trạng thái nội bộ của hàng đợi bị sai: `head` là `None` nhưng `tail` vẫn trỏ đến nút cũ.

Lỗi này chỉ bộc lộ rõ khi thêm đơn mới sau đó. `enqueue()` kiểm tra `tail is None`; nếu tail chưa được đặt lại, nó sẽ nối đơn mới vào nút cũ thay vì thiết lập cả head và tail cho nút mới.

Vì vậy, test `assert q.tail is None` kiểm tra tính nhất quán của cấu trúc dữ liệu, không chỉ kiểm tra giá trị trả về của `dequeue()`.

## 8. Kết luận

Ba lỗi trong mã cũ là:

1. `enqueue()` không cập nhật tail sau khi nối nút mới.
2. `peek()` đọc `tail.value` thay vì `head.value`.
3. `dequeue()` không đặt tail về `None` khi lấy nút cuối cùng.

Sau khi sửa, hàng đợi tuân thủ FIFO, hoạt động đúng cả khi hàng rỗng rồi được thêm đơn trở lại. Bốn thao tác `enqueue()`, `dequeue()`, `peek()` và `size()` đều có độ phức tạp O(1) khi sử dụng head, tail và biến đếm `_size`.