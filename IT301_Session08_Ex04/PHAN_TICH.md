# Phân tích lỗi: lịch sử nghe nhạc
## 1. Giá trị prev

Sau bốn lần thêm, `prev` của ZM004 và ZM002 đều là `None`. Mã cũ chỉ nối `next`, chưa đặt `prev`

## 2. Duyệt hai chiều
Duyệt xuôi dùng `next` đã được nối nên thấy đủ bốn bài. Duyệt ngược bắt đầu ở ZM004, nhưng `prev` của nó là `None` nên dừng luôn

## 3. Sửa add_last
Ở nhánh `else`, thêm `node.prev = self.tail` trước `self.tail = node`. Khi đó `self.tail` vẫn là node cũ để dùng làm node đứng trước bài mới

## 4. Sau khi sửa add_last
Lúc này dòng đó in ra `ZM001`, không còn là `None`. `head` mới là ZM002 nhưng `prev` của nó đang nối về ZM001, node vừa bỏ. `remove_first` chưa xóa liên kêt này

## 5. Sửa liên kết khi bỏ đầu
Sau khi cập nhật head, nếu head mới còn tồn tại thì đặt `self.head.prev = None`

## 6. Xóa bài duy nhất
Với mã cũ, sau khi xóa bài duy nhất thì `head` là `None` nhưng `tail` vẫn trỏ tới node cũ. Cần kiểm tra head mới, nếu nó là `None` thì cũng đặt `tail = None`

## 7. Xóa khi lịch sử rỗng
Mã cũ đọc `self.head.value` khi `head` là `None`, nên báo `AttributeError`. Cần kiểm tra `self.head is None` trước khi đọc rồi báo `IndexError("lịch sử nghe đang trống")`
## 8. Vì sao chương trình vẫn chạy
Đây là lỗi logic, không phải lỗi cú phap nên Python không báo khi chạy. Cần viết test kiểm tra kết quả hai chiều, các liên kết `prev` và `next`, với trường hợp rỗng hoặc chỉ có một bài