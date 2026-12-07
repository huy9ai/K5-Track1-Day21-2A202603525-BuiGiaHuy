# 2 · Nhật ký soát dataset

Tự đọc và tự giải từng ca từ `A01` đến `A24` trước khi đối chiếu với bảng ground truth AI sinh. Dưới đây là các ca mình đã sửa hoặc chốt lại cho khớp đặc tả ở `1-task.md`.

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| A18 | `time = 06:00`, `missing = ""` | `time = ""`, `missing = time` | Khách chỉ nói "chuyến sáng mai", không nêu giờ cụ thể. Dù HN→Sa Pa chỉ có 1 chuyến sáng `06:00`, mình chốt không cho AI tự suy giờ từ buổi để tránh đoán thay khách; bot nên hỏi xác nhận lại chuyến `06:00`. |
| A09 | Gắn `NEEDS_REVIEW`, để trống `time` (phân vân giữa `22:00` và trống) | Giữ `time = ""`, xóa nhãn `NEEDS_REVIEW` | Tin nhắn đổi vé nêu cả giờ cũ (`06:00`) và giờ mới (`22:00`). Schema chỉ có 1 cột `time` nên để trống là rõ ràng nhất, tránh hiểu nhầm giữa giờ cũ và mới. |
| A10 | Gắn `NEEDS_REVIEW`, `seat_type = ""` | Giữ `seat_type = ""`, xóa nhãn `NEEDS_REVIEW` | Khách đặt "2 giường dưới 2 giường trên", nhưng `seat_type` chỉ nhận `duoi`, `tren` hoặc trống. Đã thêm luật này vào bảng Output trong `1-task.md`. |
| A13 | `from = ""`, `missing = from;time;seats` | Giữ nguyên sau khi kiểm lại | Dù nhà xe chỉ có tuyến HN đi Sa Pa, khách không nói điểm đi nên không được tự điền `Hà Nội`. |
| A15 | Lệch cột CSV (dư 1 dấu phẩy làm `missing` bị trống, chữ `seats` nhảy sang `rationale`) | Xóa dấu phẩy thừa để `missing = seats` | Phát hiện khi kiểm tay kết quả chấm v1 ở Bước 4; sửa lại dataset và chấm lại v1. |

## Soát chéo 5 ca với bạn cùng bàn

Đã chọn 5 ca dễ gây hiểu khác nhau nhất để đối chiếu độc lập: `A09`, `A10`, `A13`, `A18`, `A20`.
- `A09`, `A10`, `A13`, `A20`: Khớp hoàn toàn về `intent`, `from`, `to`, `date`, `seats`, `missing`. Riêng `A20` (Đà Nẵng đi Sa Pa) có thảo luận xem có nên để trống `from`/`to` không — sau khi đọc lại đặc tả ("vẫn trích các trường khách nói rõ và có giá trị hợp lệ; nơi nhà xe không phục vụ thì để trống"), thống nhất giữ `from = Đà Nẵng`, `to = Sa Pa` vì cả hai địa danh đều có trong danh sách hợp lệ, còn `intent = ngoai_pham_vi` vì không có tuyến nối trực tiếp.
- `A18`: Điểm bất đồng duy nhất là có nên tự điền `06:00` cho "chuyến sáng mai" hay không. Thống nhất theo hướng chặt (để trống `time`, ghi `missing = time`) và bổ sung ghi chú vào `1-task.md` để mọi người chấm nhất quán.

*(Lưu ý tự nhắc trước khi nộp cuối: nếu kịp giờ, nhờ thêm 1 bạn cùng lớp kiểm nhanh 5 ca trên và ghi tên bạn đó vào mục này.)*

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

Ba ca AI gắn `NEEDS_REVIEW` (`A09`, `A10`, `A18`) đều đã được chốt đáp án thay vì xóa ca, và cập nhật ngược lại 3 quy tắc ngắn vào bảng Output của `ngay-21/1-task.md`:
1. Đổi vé có 2 mốc giờ thì để trống `time`.
2. Khách chọn lẫn cả giường trên và giường dưới thì để trống `seat_type`.
3. Khách chỉ nói buổi ("chuyến sáng", "chuyến tối") mà không nói giờ cụ thể thì để trống `time` (kể cả khi buổi đó chỉ có 1 chuyến).
