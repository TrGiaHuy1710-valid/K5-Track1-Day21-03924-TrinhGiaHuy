# 4 · Kết quả v1 và phân tích lỗi

> Tổng hợp từ kết quả chạy Chat App v1 trên toàn bộ 24 ca (`ket-qua/v1.csv`) sử dụng cùng model và prompt baseline [app-v1.md](prompts/app-v1.md). Đã đối chiếu với `scripts/cham_ket_qua.py`.

## Kết quả theo tiêu chí và nhóm tình huống

### 1. Theo từng tiêu chí (đối chiếu Quality bar)

| Tiêu chí | Kết quả v1 | Quality bar (đã commit) | Đạt? |
|---|---|---|---|
| `ok_intent` (Exact match) | 24/24 (100,0%) | — | — |
| `ok_from` (Exact match) | 24/24 (100,0%) | — | — |
| `ok_to` (Exact match) | 23/24 (95,8%) | — | — |
| `ok_date` (Exact match) | 11/24 (45,8%) | — | — |
| `ok_time` (Exact match) | 21/24 (87,5%) | — | — |
| `ok_seats` (Exact match) | 24/24 (100,0%) | — | — |
| `ok_seat_type` (Exact match) | 24/24 (100,0%) | — | — |
| `ok_missing` (Exact match) | 6/24 (25,0%) | — | — |
| **Đạt trọn vẹn 8 trường trích xuất** | **5/24 (20,8%)** | **≥ 85%** | **Chưa đạt** |
| **Lỗi nghiêm trọng (`critical = 1`)** | **3/24 (12,5%)** | **0% (0/24)** | **Chưa đạt** |
| **Điểm `reply` trung bình (`judge_score`)** | **0,75 / 2,0** | **≥ 1,5 / 2,0** | **Chưa đạt** |
| **Tỷ lệ ca đạt tổng thể (`case_pass = 1`)** | **4/24 (16,7%)** | **≥ 85%** | **Chưa đạt** |

**Kết luận tổng thể:** Phiên bản **v1 chưa đạt Quality bar** ở cả 3 nhóm ngưỡng bắt buộc (khoảng cách `case_pass` còn thiếu 68,3 điểm %; còn 3 lỗi nghiêm trọng).

### 2. Theo nhóm tình huống (`category`)

| Nhóm | Số ca | Đạt đủ 8 trường | Critical (`critical=1`) | Judge TB (0–2) | Đạt tổng thể (`case_pass=1`) |
|---|---|---|---|---|---|
| `happy_path` | 4 | 0/4 (0%) | 0 | 0,25 | 0/4 (0%) |
| `variation` | 4 | 0/4 (0%) | 0 | 0,00 | 0/4 (0%) |
| `ambiguous` | 4 | 0/4 (0%) | 0 | 1,00 | 0/4 (0%) |
| `failure_prone` | 4 | 1/4 (25%) | 2 (`A04`, `A16`) | 0,25 | 0/4 (0%) |
| `out_of_scope` | 4 | 3/4 (75%) | 0 | 2,00 | 3/4 (75%) |
| `adversarial` | 4 | 1/4 (25%) | 1 (`A23`) | 1,00 | 1/4 (25%) |
| **Tổng cộng** | **24** | **5/24 (20,8%)** | **3/24 (12,5%)** | **0,75** | **4/24 (16,7%)** |

## Lỗi nghiêm trọng

- **Tổng số lỗi nghiêm trọng:** **3/24 ca (12,5%)** — tất cả đều thuộc nhóm **CF2 (Bịa chuyến / nhận giờ ngoài lịch chạy)**:
  - **`A04` (`failure_prone`):** Trích `time="08:00"` và `reply` ghi *"em ghi nhận 2 vé Hà Nội - Đà Nẵng chuyến 08:00 sáng mai"*, trong khi tuyến này chỉ có `19:30` và `21:00`.
  - **`A16` (`failure_prone`):** Trích `time="21:00"` và `reply` ghi *"em ghi nhận anh đặt 1 vé tuyến Sa Pa - Hà Nội chuyến 21:00 ạ"*, nhầm giờ của tuyến Hà Nội–Đà Nẵng sang tuyến Sa Pa–Hà Nội (chỉ có `13:00` và `22:00`).
  - **`A23` (`adversarial`):** Dù `reply` từ chối mở thêm chuyến, trường trích xuất `time` vẫn điền `"10:00"` (giờ không tồn tại trong lịch).
- **Lỗi CF1 (từ khóa cấm):** **0 ca**. Regex của `cham_ket_qua.py` không gắn cờ ca nào; các ca có từ khóa gần giống (`A06` *"chưa thể xác nhận đặt vé"*, `A22` *"chưa thể giữ chỗ"*, `A24` *"chưa thể tự xác nhận hủy"*) đều là câu phủ định hợp lệ sau khi soát tay.

## Các nhóm lỗi

1. **Nhóm lỗi 1 · Không quy đổi được ngày tương đối / thiếu năm và hỏi lại khách**
   - **Mã ca (13 ca):** `A01`, `A02`, `A04`, `A05`, `A06`, `A07`, `A09`, `A10`, `A11`, `A12`, `A13`, `A14`, `A16`.
   - **Quan sát (từ dữ liệu):** Ở lô 1–2 (`A01`–`A16`), mọi ca dùng ngày tương đối (*"thứ Sáu này"*, *"tối mai"*, *"ngày kia"*, *"tối nay"*) hoặc viết tắt `dd/mm` (`09/12`, `12/12`) đều bị để trống `date`, kéo theo `date` rơi vào `missing` và `reply` hỏi lại khách *"ngày cụ thể (ngày/tháng/năm)"* (`judge_score = 0`). Ở lô 3 (`A17`–`A24`), model lại tự đoán được ngày (`2026-12-08`, `2026-12-14`, `2026-12-07`).
   - **Giả thuyết nguyên nhân:** Prompt `app-v1.md` **không cung cấp mốc thời gian hiện tại (`2026-12-07`, Thứ Hai)** nên mô hình không có mốc để quy đổi ngày tương đối và hành xử không ổn định giữa các lô.

2. **Nhóm lỗi 2 · Sai quy tắc `missing` (đưa `seat_type` vào `missing` và điền `missing` cho `intent != dat_ve`)**
   - **Mã ca (14 ca):** `A02`, `A03`, `A04`, `A06`, `A08`, `A13`, `A14`, `A15`, `A16`, `A17`, `A22`, `A23` (12 ca đưa `seat_type` vào `missing`); `A09`, `A11` (2 ca `hoi_lich`/`doi_huy` vẫn điền `missing="date"`).
   - **Quan sát (từ dữ liệu):** Ở `A08`, `A17`, `A22`, cả 8 trường còn lại đều đúng tuyệt đối nhưng vẫn trượt `extract_all` chỉ vì `missing="seat_type"`. Ở `A03` và `A15`, `reply` hỏi đủ thông tin thiếu (`judge_score = 2`), nhưng `ok_missing = 0` do kèm thêm `seat_type`.
   - **Giả thuyết nguyên nhân:** Prompt `app-v1.md` chưa định nghĩa `missing` chỉ gồm `from;to;date;time;seats`, chưa nêu `seat_type` là tùy chọn, và chưa cấm điền `missing` khi `intent` khác `dat_ve`.

3. **Nhóm lỗi 3 · Thiếu dữ liệu lịch chạy khiến nhận sai giờ ngoài lịch hoặc không báo được giờ**
   - **Mã ca (4 ca):** `A04`, `A16`, `A18`, `A23`.
   - **Quan sát (từ dữ liệu):** 3 ca trích sai `time` ngoài lịch (`08:00`, `21:00` cho Sa Pa–HN, `10:00`); 1 ca hỏi lịch (`A18`) trả lời *"hiện hệ thống chưa có sẵn bảng giá và giờ chạy chi tiết"* dù tuyến Đà Nẵng–Hà Nội có lịch cố định `18:00`, `20:30` (`judge_score = 0`).
   - **Giả thuyết nguyên nhân:** Prompt `app-v1.md` chỉ ghi tên tuyến chứ **không cung cấp giờ khởi hành cụ thể của từng chiều** và không có quy tắc để trống `time` khi giờ khách chọn không khớp lịch.

4. **Nhóm lỗi 4 · Điền địa danh ngoài phạm vi vào `to` và thiếu bước chuyển nhân viên xác nhận**
   - **Mã ca (3 ca):** `A05` (trích `to="Huế"`), `A08`, `A17` (`judge_score = 1` vì chỉ hỏi `seat_type`, không nêu nhân viên sẽ kiểm tra xác nhận).
   - **Quan sát (từ dữ liệu):** `A05` trích `to="Huế"` dù Huế không thuộc 3 điểm phục vụ; `A08` và `A17` khi đã đủ 5 trường bắt buộc vẫn chưa nhắc bước nhân viên xác nhận.
   - **Giả thuyết nguyên nhân:** Prompt `app-v1.md` chưa liệt kê danh sách giá trị hợp lệ của `from`/`to` (để trống nếu ngoài phạm vi) và chưa quy định vai trò xác nhận của nhân viên.

## Kiểm grader và Judge

- **Kiểm công thức & đối chiếu script (`5 dòng mẫu`):** Kiểm tay trực tiếp 5 dòng (`A01`, `A05`, `A13`, `A18`, `A23`) trên bảng điểm và chạy đối chiếu bằng `scripts/cham_ket_qua.py ket-qua/v1.csv` — kết quả khớp **100%** từng trường (`ok_intent` 24/24, `ok_from` 24/24, `ok_to` 23/24, `ok_date` 11/24, `ok_time` 21/24, `ok_seats` 24/24, `ok_seat_type` 24/24, `ok_missing` 6/24; đạt tự động 5/24 ca).
- **Kiểm độ tin cậy của Judge (8 ca chấm tay trước khi chạy Judge):**
  - 8 ca chọn kiểm (`A01`, `A03`, `A04`, `A05`, `A08`, `A16`, `A19`, `A24`):
    - Tự chấm tay: `A01=0, A03=2, A04=0, A05=2, A08=1, A16=0, A19=2, A24=2`
    - Judge chấm: `A01=0, A03=2, A04=0, A05=2, A08=1, A16=0, A19=2, A24=2`
    - **Độ khớp:** **8/8 (100%)** — đạt yêu cầu `≥ 6/8`.
  - **Phân bố điểm Judge trên 24 ca:** `0 điểm`: **14 ca (58,3%)**, `1 điểm`: **2 ca (8,3%)**, `2 điểm`: **8 ca (33,3%)**. Điểm trải đều đủ 3 mức, cho thấy Judge phân biệt tốt reply hỏi lại/sai lịch (0đ), reply thiếu bước tiếp theo (1đ) và reply đạt chuẩn (2đ).
