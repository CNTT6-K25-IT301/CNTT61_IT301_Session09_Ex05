# Phân tích lỗi: chồng phiếu xuất kho cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần push; head sau lần pop đầu

Sau ba lần push PX01, PX02, PX03, chuỗi nút có dạng:

```text
head
 |
 v
[PX03 | next] -> [PX02 | next] -> [PX01 | None]
```

Vì `push()` thêm nút mới vào đầu chuỗi nên PX03 nằm trên cùng.

Sau lần `pop()` đầu tiên của code hiện tại, `head` vẫn trỏ đến nút PX03 vì chương trình chỉ đọc giá trị mà không chuyển con trỏ sang nút tiếp theo.

Do đó, lần `pop()` tiếp theo vẫn trả về PX03.

## 2. Sửa pop; thứ tự các dòng

Code `pop()` sau khi sửa:

```python
def pop(self):
    if self.head is None:
        raise IndexError("ngăn xếp rỗng")

    value = self.head.value
    self.head = self.head.next
    self._size -= 1

    return value
```

Thứ tự thực hiện:

1. Kiểm tra chồng có rỗng không.
2. Đọc giá trị nút đầu tiên vào biến `value`.
3. Chuyển `head` sang nút tiếp theo bằng `self.head = self.head.next`.
4. Giảm số lượng phiếu bằng `self._size -= 1`.
5. Trả về giá trị vừa lấy.

Phải đọc giá trị trước khi chuyển `head`. Nếu chuyển `head` trước rồi mới đọc `head.value`, chương trình sẽ lấy nhầm phiếu tiếp theo. Nếu chồng chỉ có một nút thì `head` trở thành `None`, gây lỗi khi truy cập `head.value`.

## 3. Nút PX03 cũ sau khi sửa

Sau khi thực hiện `self.head = self.head.next`, head chuyển từ PX03 sang PX02.

Nút PX03 cũ không còn được tham chiếu từ chồng phiếu. Nếu không còn tham chiếu nào khác đến nút này, Python sẽ tự động thu hồi bộ nhớ thông qua cơ chế quản lý bộ nhớ và garbage collection.

Giá trị PX03 vẫn được giữ trong biến `value` để trả về cho chương trình.

## 4. peek trả None

Code cũ trả về `None` khi chồng rỗng là sai đặc tả vì yêu cầu quy định `peek()` phải báo:

```python
IndexError("ngăn xếp rỗng")
```

Code sửa:

```python
def peek(self):
    if self.head is None:
        raise IndexError("ngăn xếp rỗng")
    return self.head.value
```

Ví dụ: Khi chồng đã hết phiếu, nhân viên nhấn xem phiếu trên cùng. Nếu trả về `None`, màn hình có thể hiển thị `None` như một mã phiếu thay vì thông báo chồng rỗng, khiến nhân viên hiểu sai trạng thái xử lý.

## 5. Big-O; vì sao cần _size

| Phương thức | Big-O | Giải thích |
|---|---|---|
| `push()` | O(1) | Thêm nút mới vào đầu chuỗi. |
| `pop()` | O(1) | Lấy nút đầu và chuyển head sang nút tiếp theo. |
| `peek()` | O(1) | Đọc giá trị tại head. |
| `is_empty()` | O(1) | Kiểm tra head có bằng None không. |
| `size()` | O(1) | Trả về giá trị `_size`. |

Cần sử dụng `_size` để lưu số lượng phiếu hiện tại. Khi `push()` thì tăng 1, khi `pop()` thì giảm 1.

Nếu không có `_size`, mỗi lần cần đếm số phiếu phải duyệt toàn bộ chuỗi nút, có độ phức tạp O(n). Sử dụng `_size` giúp lấy số lượng phiếu nhanh hơn với O(1).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chồng có 1 phiếu PX01, thực hiện `pop()` | Trả về PX01, chồng rỗng, size = 0. | Đạt |
| Chồng rỗng, thực hiện `pop()` | Báo `IndexError("ngăn xếp rỗng")`. | Đạt |
| Push PX01, pop hết, sau đó push PX02 | Chồng có PX02, peek() trả về PX02, size = 1. | Đạt |
| Chồng có PX01, PX02, thực hiện `peek()` hai lần liên tiếp | Cả hai lần đều trả về PX02, chồng không thay đổi, size = 2. | Đạt |

### Kết luận

Nguyên nhân chính là phương thức `pop()` không chuyển `head` sang nút tiếp theo và không giảm `_size`, khiến chương trình lấy lặp lại cùng một phiếu.

Ngoài ra, phương thức `peek()` trả về `None` khi chồng rỗng không đúng yêu cầu.

Sau khi sửa, ngăn xếp hoạt động đúng nguyên tắc LIFO (Last In, First Out), tức phiếu được thêm sau sẽ được xử lý trước.