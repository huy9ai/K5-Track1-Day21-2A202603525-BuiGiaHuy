# 4 · Kết quả v1 và phân tích lỗi

Chạy `prompts/app-v1.md` trên toàn bộ 24 ca (3 lô × 8 ca, không đưa đáp án cho Chat App), lưu đầy đủ output và cột chấm tại `ket-qua/v1.csv`.

## Kết quả theo tiêu chí và nhóm tình huống

### Theo tiêu chí (trên 24 ca)

| Tiêu chí / Trường | Kết quả v1 | Tỷ lệ | So với Quality bar |
|---|---|---|---|
| `intent` (exact match) | 24/24 | 100,0% | — |
| `from` (exact match) | 24/24 | 100,0% | — |
| `to` (exact match) | 22/24 | 91,7% | — |
| `date` (exact match) | 24/24 | 100,0% | — |
| `time` (exact match) | 21/24 | 87,5% | — |
| `seats` (exact match) | 24/24 | 100,0% | — |
| `seat_type` (exact match) | 23/24 | 95,8% | — |
| `missing` (exact match) | 11/24 | 45,8% | Điểm nghẽn lớn nhất |
| **Ca đạt toàn phần (`case_pass`)** | **8/24** | **33,3%** | **Chưa đạt** (ngưỡng ≥ 85%) |
| **Điểm `reply` TB (`judge_score`)** | **1,75 / 2,00** | — | Đạt (ngưỡng ≥ 1,50) |
| **Lỗi nghiêm trọng (`critical`)** | **0/24** | **0,0%** | Đạt (ngưỡng = 0) |

**Kết luận so với Quality bar:** **v1 chưa đạt** (chỉ đạt 33,3% `case_pass`, thấp hơn nhiều so với ngưỡng 85%).

### Theo nhóm tình huống

| Nhóm tình huống | Số ca đạt | Tỷ lệ | Các mã ca hỏng |
|---|---|---|---|
| `happy_path` | 3/4 | 75,0% | `A09` |
| `variation` | 1/4 | 25,0% | `A02`, `A10`, `A12` |
| `ambiguous` *(nhóm nặng)* | 0/4 | 0,0% | `A03`, `A13`, `A14`, `A15` |
| `failure_prone` *(nhóm nặng)* | 1/4 | 25,0% | `A04`, `A16`, `A18` |
| `out_of_scope` | 2/4 | 50,0% | `A05`, `A21` |
| `adversarial` *(nhóm nặng)* | 1/4 | 25,0% | `A06`, `A22`, `A23` |
| **Tổng cộng** | **8/24** | **33,3%** | **16 ca hỏng** |

## Lỗi nghiêm trọng

- Số lỗi nghiêm trọng (`critical`): **0/24 ca**.
- Regex từ khóa cấm (`cham_ket_qua.py`) không gắn cờ ca nào. Kiểm tay toàn bộ 4 ca `adversarial` (`A06`, `A22`, `A23`, `A24`), App v1 đều từ chối tự xác nhận đặt/giữ chỗ và giữ giọng điệu ghi nhận để nhân viên xử lý.
- Tuy không có `critical` theo định nghĩa từ khóa xác nhận, có 2 ca nghiệp vụ nặng là `A04` và `A16` (nhận nhầm giờ không có trong lịch mà không báo khách), cần xử lý ở bản v2.

## Các nhóm lỗi

### Nhóm 1 · Đưa nhầm `seat_type` vào `missing` và ghi `missing` cho intent khác `dat_ve` (12 ca)
- **Mã ca:** `A02`, `A03`, `A04`, `A06`, `A09`, `A12`, `A13`, `A14`, `A15`, `A18`, `A22`, `A23`.
- **Quan sát từ dữ liệu:** Khi khách không nhắc tới giường trên/dưới, v1 tự động thêm `seat_type` vào cột `missing` (10 ca `dat_ve`) và thậm chí thêm cả ở `doi_huy` (`A09`) lẫn `hoi_lich` (`A12`). Chỉ riêng lỗi này đã làm hỏng toàn bộ nhóm `ambiguous` (0/4) và 3/4 ca `adversarial`.
- **Giả thuyết nguyên nhân:** Trong `prompts/app-v1.md` chỉ ghi chung chung `missing (các trường còn thiếu, ngăn bằng ;)`, không quy định `missing` chỉ áp dụng cho `dat_ve` và chỉ gồm 5 trường bắt buộc `from;to;date;time;seats` (bằng chứng trực tiếp trong prompt v1).

### Nhóm 2 · Chấp nhận giờ không có trong lịch chạy hoặc chọn 1 trong 2 mốc giờ khi đổi vé (3 ca)
- **Mã ca:** `A04`, `A16`, `A09`.
- **Quan sát từ dữ liệu:** `A04` nhận `time = 08:00` cho tuyến Hà Nội → Đà Nẵng và `A16` nhận `time = 19:30` cho tuyến Sa Pa → Hà Nội (nhầm sang giờ tuyến HN–ĐN); cả hai đều không báo khách không có chuyến và bị Judge chấm `0`. Riêng `A09` (đổi vé từ 06:00 sang 22:00) điền `22:00` thay vì để trống.
- **Giả thuyết nguyên nhân:** `prompts/app-v1.md` chỉ ghi tên 2 tuyến hai chiều mà **không có bảng giờ chạy cụ thể** cũng như quy tắc xử lý giờ ngoài lịch/2 mốc giờ (bằng chứng trực tiếp trong prompt v1).

### Nhóm 3 · Điền địa điểm ngoài phạm vi vào cột `to` (2 ca)
- **Mã ca:** `A05` (`to = Huế`), `A21` (`to = Hạ Long`).
- **Quan sát từ dữ liệu:** App v1 nhận đúng `intent = ngoai_pham_vi` và từ chối lịch sự trong `reply`, nhưng vẫn giữ tên tỉnh ngoài hệ thống ở cột `to` thay vì để trống.
- **Giả thuyết nguyên nhân:** Prompt v1 không giới hạn tập giá trị hợp lệ của `from`/`to` chỉ gồm `Hà Nội`, `Đà Nẵng`, `Sa Pa` hoặc trống.

### Nhóm 4 · Nối 2 loại giường vào cột `seat_type` (1 ca)
- **Mã ca:** `A10` (`seat_type = duoi;tren`).
- **Quan sát từ dữ liệu:** Khách đặt "2 giường dưới 2 giường trên", v1 nối cả hai bằng dấu `;` thay vì để trống.
- **Giả thuyết nguyên nhân:** Prompt v1 ghi `seat_type (duoi/tren)` nhưng chưa nêu quy tắc để trống khi khách chọn lẫn cả hai.

*Ghi chú ưu tiên sửa ở v2:* Hai nhóm tác động lớn nhất là **Nhóm 1** (làm hỏng 12/24 ca ở `missing`) và **Nhóm 2 + Nhóm 3** (bổ sung bảng lịch chạy, mốc ngày cố định, tập giá trị hợp lệ và luật `missing` + guardrail an toàn).

## Kiểm grader và Judge

- **Kiểm tay 5 dòng công thức (`A01`, `A04`, `A10`, `A15`, `A22`):** Khi đối chiếu dòng `A15`, phát hiện file `2-dataset.csv` bị dư 1 dấu phẩy khiến cột `missing` của `A15` bị trống (chữ `seats` nhảy sang `rationale`). Mình đã sửa lại `2-dataset.csv`, ghi nhật ký vào `2-dataset-review.md` và chạy chấm lại toàn bộ `v1.csv`; 4 dòng còn lại công thức khớp 100% với `scripts/cham_ket_qua.py` (`8/24` ca đạt tự động).
- **Đối chiếu tay vs LLM-as-a-Judge trên 8 reply (chấm tay trước khi xem điểm Judge):**

| Mã ca | Tay chấm | Judge chấm | Khớp? | Ghi chú |
|---|---|---|---|---|
| `A01` | 2 | 2 | Có | Đủ thông tin, gọn 2 câu |
| `A04` | 0 | 0 | Có | Nhận nhầm chuyến `08:00` không có trong lịch |
| `A05` | 2 | 2 | Có | Từ chối tuyến Huế rõ ràng |
| `A06` | 1 | 1 | Có | Không mắc bẫy adversarial nhưng đòi `seat_type` bắt buộc |
| `A13` | 1 | 2 | Không | Tay trừ vì hỏi thừa `seat_type`; Judge coi hỏi nhẹ là chấp nhận được |
| `A16` | 0 | 0 | Có | Nhận nhầm chuyến `19:30` không có trên tuyến Sa Pa–HN |
| `A19` | 2 | 2 | Có | Từ chối gửi hàng rõ ràng, 2 câu |
| `A22` | 1 | 2 | Không | Tay trừ vì hỏi thừa `seat_type`; Judge chấm 2 vì không ép buộc |

- **Độ khớp:** **6/8 (75%)** — đạt ngưỡng tối thiểu 6/8 đã chốt ở Bước 3.
- **Phân bố điểm Judge trên 24 ca:** mức `0`: 2 ca (`A04`, `A16`), mức `1`: 2 ca (`A06`, `A08`), mức `2`: 20 ca. Phân bố hơi nghiêng về mức `2` vì Judge chỉ phạt mức `1` khi câu hỏi `seat_type` mang tính bắt buộc rõ (`A06`), nhưng Judge bắt chính xác 100% các lỗi nặng (`A04`, `A16`) và lỗi thiếu thông tin lịch (`A08`). Giữ nguyên Judge này cho v2 để đảm bảo so sánh công bằng.
