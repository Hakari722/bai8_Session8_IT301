# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. `current` ở đâu sau `play_first()` và `next_song()`? `prev_song()` hiện tại dời theo liên kết nào?

- Sau `play_first()`: `current` trỏ tới `ZM001` (`head`).
- Sau `next_song()`: `current` dời sang `ZM002`.
- Lệnh `prev_song()` của mã hiện tại viết `self.current = self.current.next`, tức dời theo liên kết **`next`** (đi tới) thay vì `prev`, nên nhảy sang node **`ZM003`**.

## 2. Dòng lệnh cần sửa trong `prev_song`

Đổi dòng `self.current = self.current.next` thành:

```python
self.current = self.current.prev
```

## 3. Lần bấm "Bài trước" thứ hai: `current` thành gì? Vì sao `AttributeError`?

- Ở lần bấm "Bài trước" thứ hai của mã hiện tại, `current` đang ở `ZM003` (bài cuối, có `current.next` là `None`).
- Lệnh `self.current = self.current.next` gán `self.current` thành **`None`**.
- Ngay sau đó, dòng `return "Đang phát: " + self.current.value` truy cập `None.value` nên Python báo `AttributeError: 'NoneType' object has no attribute 'value'`.

## 4. Vì sao phải kiểm tra biên trước khi dời `current`?

- Sau lỗi đó, `self.current` đã bị ghi đè thành `None`, nên trình phát **không còn biết** bài đang phát là bài nào (mất dấu vị trí hiện tại).
- Vì vậy phải kiểm tra biên **trước khi** gán `self.current = ...`; nếu đang ở biên thì giữ nguyên `self.current` và trả về thông báo tương ứng.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng `current`

- Đang ở bài cuối (khi `current is not None`): `self.current.next is None`.
- Đang ở bài đầu (khi `current is not None`): `self.current.prev is None`.

## 6. Trình phát mới mở: `current` là gì? `next_song()` báo lỗi gì?

- Với trình phát mới mở (`Player()`), `self.current` có giá trị **`None`** (chưa phát bài nào).
- `next_song()` của mã hiện tại báo lỗi `AttributeError: 'NoneType' object has no attribute 'next'` tại dòng `self.current = self.current.next`.

## 7. `play_first()` khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

- Khi danh sách trống (`self.head is None`), `play_first()` của mã hiện tại gán `self.current = None` rồi truy cập `self.current.value` ở dòng `return`, gây ra `AttributeError: 'NoneType' object has no attribute 'value'`.
- **Cách sửa:** Kiểm tra `if self.head is None: return "Danh sách phát đang trống."` trước khi gán `self.current = self.head`.

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

- Với danh sách liên kết đôi có con trỏ `current`, mỗi lần bấm `next_song()` hoặc `prev_song()` chỉ mất **1 bước** ($O(1)$) vì chỉ cần đi theo `current.next` hoặc `current.prev`, dù danh sách có 3 bài hay 3.000 bài.
- Nếu dùng **danh sách liên kết đơn** (chỉ có `next`, không có `prev`), nút "Bài trước" phải duyệt lại từ `head` để tìm node có `node.next is current`, nên tốn tới **$n$ bước** ($O(n)$ trong trường hợp xấu nhất khi `current` ở cuối).

## Bảng trạng thái (trên danh sách `["ZM001", "ZM002", "ZM003"]` sau khi sửa)

| Thao tác | `current` trước | `current` sau | Thông báo trả về |
|---|---|---|---|
| `play_first()` | `None` | `ZM001` | `Đang phát: ZM001` |
| `next_song()` | `ZM001` | `ZM002` | `Đang phát: ZM002` |
| `prev_song()` | `ZM002` | `ZM001` | `Đang phát: ZM001` |
| `prev_song()` | `ZM001` | `ZM001` | `Đã ở bài đầu, không thể lùi.` |
| `next_song()` ở `ZM003` | `ZM003` | `ZM003` | `Đã ở bài cuối, không thể chuyển tiếp.` |
