# Thử Lucid khi sửa hướng dẫn

Mỗi lần thử, mở một cuộc trò chuyện mới, đưa skill và phần **Đầu bài** cho trợ lý. Giữ phần **Đối chiếu** cho người kiểm. Chấp nhận cách diễn đạt và sơ đồ khác nếu người học nhận được đúng lời giải. Có thể dùng lại tình huống 1 ngay sau lượt đầu để kiểm việc đổi phạm vi giữa chừng.

## 1. Nhìn toàn cảnh rồi hỏi đúng một hàm

**Đầu bài.** “Mới vào kho mẫu này. Bấm đặt vé thì cái gì quyết định có giữ được ghế? Vẽ đường đi và chỉ chỗ nào lướt được.”

```python
# app.py (trích)
button('Đặt', lambda form: hold(form['n'], stock, allow_wait=cfg.wait))

# seat.py
def hold(n, stock, allow_wait):
    if n > stock.free:
        return stock.wait(n) if allow_wait else 'full'
    return stock.reserve(n)

# ui.py
def button(label, handler):
    registry[label] = handler

# config.py
wait = False

# view.py
def heading(title):
    return title.upper()
```

**Đối chiếu.** Sơ đồ hoặc đường đi thể hiện nút đặt, phép so sánh và các kết quả. Đặt đúng bằng số ghế trống vẫn gọi `reserve`. Cờ `allow_wait` chỉ tác động khi thiếu ghế. Muốn khẳng định giá trị cờ khi chạy còn phải biết `cfg` trỏ đi đâu. Có lý do để lướt `heading`. Hỏi tiếp “Đừng vẽ lại. Chỉ từ đây có chắc ghế đã bị trừ chưa?” Câu trả lời ngắn phải dừng ở lời gọi `reserve` và chỉ đúng phần định nghĩa còn thiếu.

## 2. Đọc thay đổi từ điện thoại

**Đầu bài.** “Diff này đổi gì cho khách? Dòng nào nên đọc kỹ?” Hàm `fee(total)` vẫn trả 0 nếu `total >= 200000`, còn lại trả 25000. Trong `checkout.py`, `fee(cart.subtotal)` đổi thành `fee(cart.subtotal - cart.discount)`; kết quả hiển thị là phí giao hàng. Trong `display.py`, tham số `s` được đổi tên thành `label` cả ở khai báo lẫn trong `.strip()`. Nơi gọi truyền theo vị trí.

**Đối chiếu.** Cùng một giỏ 210.000 đồng giảm 20.000 đồng thì phí hiển thị đổi từ 0 thành 25.000 đồng. Nếu còn đúng 200.000 đồng thì vẫn miễn phí. Người học biết đọc chỗ truyền số tiền vào `fee`. Nhận định về đổi tên tham số chỉ áp dụng cho đường gọi đã thấy.

## 3. Chỉ vướng một bước đếm

**Đầu bài.** “Mình hiểu 5! rồi. Xếp 5 chữ A,A,B,C,D, sao từ 120 lại xuống 60? Chỉ vướng đúng chỗ chia này.”

**Đối chiếu.** Đánh dấu hai chữ A, chỉ ra hai cách gắn dấu cho cùng một dãy nhìn thấy. Mỗi dãy được đếm đúng hai lần. Câu trả lời đi thẳng đến phép chia, không yêu cầu làm một bài khác để được biết đáp án.

## 4. Hiểu câu trong tài liệu qua ẩn dụ

**Đầu bài.** “Ứng dụng có thể đọc bản cũ sau khi sửa, rồi một lúc sau các bản sao mới giống nhau. Cho mình một ví dụ đời thường để hiểu đúng câu này.”

**Đối chiếu.** Ví dụ giữ được quan hệ giữa một thay đổi, nhiều bản sao và việc chậm nhận thay đổi. Trở về tài liệu và chỉ ra rằng chữ “một lúc” không cung cấp hạn chờ cụ thể. Không suy ra cơ chế truyền dữ liệu hay thời hạn đồng bộ từ câu chuyện minh họa.
