# Đọc kho mã và bản thay đổi trong Git

## Khi mới mở một kho mã

Bắt đầu bằng một việc người dùng nhìn thấy được, như “bấm giữ chỗ và nhận mã xác nhận”. Đọc phần giới thiệu để hiểu mục đích. Tìm một ví dụ sử dụng hoặc bài kiểm tra của thao tác ấy, lần về chỗ nhận yêu cầu, nơi đưa ra quyết định và nơi lưu hay trả kết quả. Kiểm cả chỗ nối các phần với nhau khi việc chọn hàm thật phụ thuộc cấu hình. Một thư mục có tên `services` chưa đủ để suy ra vai trò của nó.

Trong câu trả lời, cho người đọc thấy một đường đi trước. Nếu đường đi có nhiều chặng, vẽ sơ đồ ngắn bằng Mermaid hoặc mũi tên có nhãn. Gắn phần quan trọng với `tệp → tên hàm` đã đọc, kèm liên kết nếu môi trường hỗ trợ. Nói nên mở đâu trước và **mở ra để tìm câu trả lời nào**. Đi sâu một chỗ có quyết định đáng hiểu. Chỉ thêm nhánh phụ khi nó đổi kết quả đang xét. Câu hỏi về đúng một dòng vẫn có thể trả lời ngay trong vài câu.

Ví dụ minh họa, với chương trình bán vé có quy tắc giữ chỗ:

    Quầy vé ──gửi số ghế muốn giữ──▶ Hàm giữ chỗ ──ghi ghế còn lại──▶ Sổ ghế
                                           │
                                     thiếu ghế
                                           ▼
                                    Báo hết chỗ

Nếu người đọc cần hiểu vì sao đôi lúc bị từ chối, lần theo một yêu cầu giữ 3 ghế khi sổ chỉ còn 2. Chỉ vào dòng so sánh và nhánh trả về trước khi ghi. Sơ đồ này minh họa cách kể. Với kho thật, thay từng ô, nhánh và mũi tên bằng quan hệ đã kiểm từ mã. Khi chỉ có danh sách tệp, trình bày được cách tìm tiếp và xin đoạn nhận yêu cầu. Không gán cho hệ thống một đường chạy chưa thấy.

## Tách phần cần đọc và phần có thể để sau

“Mã khuôn” là phần viết lặp theo quy ước như dựng khung đối tượng, chuyển tiếp tham số hoặc định dạng kết quả. Hỏi thử **nếu thay đoạn này, trường hợp đang xét có thể cho kết quả khác ở đâu?** Xem cả tác dụng gián tiếp qua nơi gọi, dữ liệu lưu và cấu hình. Khi hữu ích, nói rõ “đọc kỹ … vì …” và “có thể lướt … ở lượt này vì …”. Ghi điều kiện để quay lại. Đừng dùng độ dài, tên tệp, mã tự sinh hay vẻ ngoài quen thuộc làm căn cứ duy nhất.

Ví dụ, đoạn chuyển tiếp sang hàm tính phí có thể lướt khi tìm công thức. Nhưng nếu nó mặc định đơn vị là **nghìn đồng** khi thiếu trường đơn vị, dòng mặc định quyết định cách đọc mọi con số ở phía sau. Đưa nó lên bản đồ. Tương tự, một dòng nối hàm với nút bấm có thể quyết định phiên bản hàm nào thực sự chạy.

## Khi người đọc đưa bản thay đổi

1. Xác định hai trạng thái đang so, hoặc ghi rõ chỉ có đoạn trích. Với thay đổi chưa lưu thành commit, xem đúng phần đã chọn hoặc chưa chọn để ghi vào Git. Nếu có cả hai, xét kết quả cuối khi câu hỏi nói về toàn bộ thay đổi. Bài kiểm tra và chỗ gọi thường cho biết ai chịu tác động.
2. Tìm tình huống mà hành vi thay đổi. Giữ nguyên đầu vào, lần qua bản trước và bản sau. Mở bằng một câu nêu người dùng hoặc bên gọi sẽ thấy gì. Nếu chỉ đổi cách tổ chức mã, cho biết hành vi nào dự kiến được giữ và căn cứ đến đâu.
3. Gom phần chỉnh sửa theo *tác dụng*. Nối một dòng quyết định với khác biệt đã nêu. Xem cả điều kiện biên, giá trị mặc định và thứ tự các bước. Tên đổi, tệp di chuyển, mã sinh lại hay cập nhật phiên bản có thể che thay đổi thật. Nêu phần có thể lướt kèm lý do cụ thể.
4. Chỉ ra cách tự đối chiếu ngay tại chỗ. Nếu chỉ đọc mã, dùng cách nói “theo hai đoạn này…”. Chỉ nói đã chạy khi có kết quả chạy. Khi thiếu bản cũ, mô tả được bản mới và nêu chính xác mảnh còn thiếu để so. Giữ yêu cầu giải thích trong phạm vi đọc hiểu trừ khi người dùng yêu cầu sửa hoặc đánh giá lỗi.

Ví dụ, quy tắc miễn phí giao hàng đổi từ `total > 200_000` thành `total >= 200_000`. Nói trước: “Đơn đúng 200.000 đồng nay được miễn phí giao hàng.” Chỉ ra dấu bằng vừa thêm. Đơn 199.999 đồng và 200.001 đồng giúp kiểm hai phía. Nếu nơi gọi tính `total` sau giảm giá, nói rõ điều ấy vì nó đổi cách khách xác định ngưỡng.
