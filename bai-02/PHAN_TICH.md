# Phân tích và thiết kế: tổng đài Mobifone

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hàng chờ | Lựa chọn `"1"` (`str`) | In từng dòng `1. CG001 \| 0901234567`, … theo thứ tự đến, rồi in `Đang chờ: <n> cuộc gọi`. | Khi rỗng, chỉ in `Đang chờ: 0 cuộc gọi`. |
| 2. Có cuộc gọi đến | Lựa chọn `"2"` và số điện thoại (`str` để giữ số `0` đầu) | Bỏ khoảng trắng ở hai đầu. Nếu số có đúng 10 chữ số `0`–`9`, bắt đầu bằng `0` và chưa có trong hàng, in `Đã xếp <mã> (<số>), vị trí <n>.` | Nếu hàng vừa rỗng thì cuộc gọi mới ở vị trí 1. Số đang chờ: `Lỗi: Số <số> đang trong hàng chờ`. Số thiếu/thừa chữ số, sai ký tự đầu hoặc có ký tự không phải chữ số: `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`. Số đã được nhận có thể gọi lại và được cấp mã mới. |
| 3. Nhận cuộc gọi | Lựa chọn `"3"` (`str`) | Lấy cuộc gọi đầu hàng và in `Đang nghe <mã> (<số>).` | Khi rỗng: `Lỗi: Không có cuộc gọi đang chờ`. Nhận cuộc cuối thì cả `head` và `tail` về `None`. |
| 4. Xem cuộc gọi tiếp theo | Lựa chọn `"4"` (`str`) | `Tiếp theo: <mã> (<số>)` | Xem liên tiếp vẫn ra cùng một cuộc gọi nếu hàng không đổi. Khi rỗng: `Không có cuộc gọi đang chờ.` |
| 5. Thoát | Lựa chọn `"5"` (`str`) | `Tổng đài kết thúc ca trực. Tạm biệt!` | Kết thúc vòng lặp. |
| Lựa chọn không hợp lệ | Chuỗi ngoài `"1"`–`"5"` sau khi bỏ khoảng trắng ở hai đầu | Không chạy chức năng nào. | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi in lại menu. |

## 2. Luồng chương trình

1. Gọi `make_queue()` để tạo hàng chờ ban đầu với `CG001`, `CG002`, `CG003`.
2. In menu, đọc lựa chọn. Với `1`, liệt kê hàng từ `head`; với `2`, đọc số và gọi `incoming`; với `3`, gọi `answer`; với `4`, kiểm tra hàng rỗng rồi dùng `peek` nếu có cuộc gọi.
3. `incoming` kiểm tra định dạng trước, sau đó duyệt các nút đang chờ để tìm số trùng. Chỉ khi hợp lệ mới tăng bộ đếm `issued` và thêm cuộc gọi vào cuối hàng. `answer` lấy từ đầu hàng nhưng không giảm `issued`, nên mã cũ không bị dùng lại.
4. Khi có `ValueError`, menu in `Lỗi: <thông báo>` rồi quay về bước 2. Lựa chọn sai cũng quay về menu mà không thay đổi hàng chờ. Chọn `5` (hoặc hết luồng nhập) thì in lời chào và thoát.

`tong_dai.py` chỉ xử lý dữ liệu và trả kết quả hoặc báo ngoại lệ; `main.py` chịu trách nhiệm nhập và in.

## 3. Sơ đồ head, tail

```text
Ban đầu (_size = 3)
head → [CG001] → [CG002] → [CG003] → None
                           ↑ tail

Nhận CG001 (_size = 2)
head → [CG002] → [CG003] → None
                 ↑ tail

Nhận CG002 (_size = 1)
head → [CG003] → None
       ↑ tail (cùng nút với head)

Nhận CG003 (_size = 0)
head = None, tail = None

Cuộc gọi mới, ví dụ 0901234567 gọi lại (_size = 1)
head → [CG004] → None
       ↑ tail (cùng nút với head)
```

## 4. Big-O và so với list

`head` cho phép xem hoặc lấy ngay cuộc gọi đến trước nhất. `tail` cho phép nối nút mới vào cuối hàng mà không phải đi từ `head` để tìm nút cuối. `_size` giữ sẵn số nút; hàng rỗng có `_size = 0` và cả hai đầu đều là `None`.

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `enqueue` | O(1) | O(1), một nút mới |
| `dequeue`, `peek`, `is_empty`, `size` | O(1) | O(1) |
| `incoming` | O(n) trong trường hợp xấu nhất vì phải kiểm tra trùng; nối nút vẫn O(1) | O(1) |
| `answer` | O(1) | O(1) |
| `waiting` | O(n) | O(n) cho danh sách kết quả dùng để in |

Với `n` cuộc gọi, hàng đợi chiếm O(n) bộ nhớ. `list.pop(0)` phải dịch các phần tử còn lại sang trái, tốn O(n) mỗi lần lấy đầu. `dequeue` chỉ đổi `head`, cập nhật `_size` và đặt lại `tail` khi lấy nút cuối, nên vẫn O(1) dù hàng chờ dài.
