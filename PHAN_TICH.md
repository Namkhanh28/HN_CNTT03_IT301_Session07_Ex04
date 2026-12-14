# Phân tích lỗi: lịch sử nghe nhạc

# Phân tích lỗi: lịch sử nghe nhạc

## 1. Sau bốn lệnh add_last, prev của ZM004 và của ZM002 là gì?

- `ZM004.prev = None`.
- `ZM002.prev = None`.

Nguyên nhân: Hàm `add_last` chỉ cập nhật `self.tail.next = node` mà chưa cập nhật `node.prev`.

## 2. Vì sao duyệt xuôi đủ bốn bài, duyệt ngược chỉ được một bài?

- Duyệt xuôi sử dụng `next`, đã được cập nhật đầy đủ nên đi qua cả bốn node.
- Duyệt ngược sử dụng `prev`, chưa được cập nhật nên từ `ZM004` gặp `None` và dừng lại.

## 3. Dòng lệnh cần thêm trong add_last: ở nhánh nào, trước hay sau self.tail = node, vì sao?

Thêm dòng:

```python
node.prev = self.tail
```

Vị trí: Trong nhánh `else`, đặt trước dòng `self.tail = node`.

Lý do: Cần lưu node cuối hiện tại làm node đứng trước node mới trước khi cập nhật `tail` sang node mới.

## 4. Sau khi sửa add_last, dòng "Bài đứng trước bài cũ nhất" in ra gì? Vì sao?

In ra một đối tượng `Node` (không phải `None`).
Nguyên nhân: `head` vẫn đang giữ liên kết `prev` tới node `ZM001` đã bị bỏ. Hàm `remove_first` chưa xóa liên kết ngược này.

## 5. Lệnh cần thêm trong remove_first để head mới không còn liên kết về node đã bỏ

Thêm dòng:

```python
self.head.prev = None
```

Đặt sau khi cập nhật `self.head`.

Lý do: Xóa liên kết ngược từ node đầu mới về node cũ đã bị loại khỏi lịch sử.

## 6. Lịch sử một bài: sau remove_first thì head, tail là gì? Sửa thế nào?

Với mã hiện tại:

- `head = None`.
- `tail` vẫn trỏ tới node cũ vì chưa được cập nhật.

Cách sửa: Kiểm tra nếu `self.head` trở thành `None` sau khi xóa thì cập nhật:

```python
self.tail = None
```

Khi đó cả `head` và `tail` đều là `None`.

## 7. remove_first trên lịch sử trống: vì sao AttributeError? Kiểm tra gì, báo lỗi nào?

Nguyên nhân: Khi lịch sử trống, `self.head = None`. Truy cập `self.head.value` sẽ gây `AttributeError` vì `None` không có thuộc tính `value`.

Cách sửa: Kiểm tra lịch sử trước khi truy cập:

```python
if self.head is None:
    raise IndexError("lịch sử nghe đang trống")
```

## 8. Vì sao không báo lỗi mà kết quả vẫn sai? Phát hiện loại lỗi này bằng cách nào?

Đây là lỗi logic: chương trình vẫn chạy bình thường nhưng kết quả không đúng yêu cầu.

Cách phát hiện:

- Kiểm thử kết quả thực tế với kết quả mong đợi.
- Viết unit test bằng `pytest`.
- Kiểm tra các trường hợp đặc biệt: danh sách rỗng, một node và nhiều node.
- Kiểm tra cả hai chiều liên kết `next` và `prev` sau mỗi thao tác.
