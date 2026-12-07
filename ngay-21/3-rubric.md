# 3 · Rubric, graders và quality bar

> Chốt theo [Bước 3](../docs/05-rubric.md). **Lưu ý:** Dán kết quả chạy thử 5 input ở mục Vibe check (và chỉnh rubric nếu phát hiện kiểu lỗi mới), rồi **`git commit` file này TRƯỚC khi tạo hoặc commit `ket-qua/v1.csv`**.

## Vibe check 5 input

Chạy prompt [app-v1.md](prompts/app-v1.md) trong một **ngữ cảnh Chat App độc lập** (không chứa đáp án và không đọc file workspace) với 5 input mẫu (`A02`, `A03`, `A04`, `A05`, `A06`), quan sát được 4 kiểu lỗi lặp lại rõ rệt:

1. **Bỏ trống `date` với ngày tương đối và hỏi lại khách (`A02`, `A04`, `A06`):** Do prompt v1 không có mốc ngày hôm nay (`2026-12-07`), cả *"tối mai"*, *"sáng mai"* và *"tối nay"* đều bị để `date=""`, đẩy `date` vào `missing` và `reply` hỏi lại *"ngày đi cụ thể"* dù khách đã nói rõ.
2. **Nhận giờ không có trong lịch chạy (`A04` — Critical Failure CF2):** Khách đặt *"8h sáng mai"* tuyến Hà Nội – Đà Nẵng (chỉ có `19:30`, `21:00`), nhưng app vẫn trích `time="08:00"` và trong `reply` ghi *"em ghi nhận 2 vé... chuyến 08:00 sáng mai"*.
3. **Đưa `seat_type` vào `missing` (`A02`, `A03`, `A04`, `A06`):** App tự coi `seat_type` là trường bắt buộc nên liên tục thêm `seat_type` vào `missing` và hỏi khách chọn tầng dưới/tầng trên dù đặc tả không bắt buộc.
4. **Điền địa điểm ngoài phạm vi vào `to` (`A05`):** Với *"Hà Nội đi Huế"*, app điền `to="Huế"` thay vì để trống `to` theo bảng giá trị hợp lệ; đồng thời ở `A06`, khi bị ép xác nhận, `reply` chưa nhắc nhân viên tổng đài sẽ kiểm tra xác nhận lại.

## Tiêu chí và phương pháp chấm

Mỗi kiểu lỗi chỉ thuộc **đúng một mức** (`0`, `1` hoặc `2`) để hai người chấm hoặc Judge ra cùng kết luận.

| Tiêu chí | 0 · Fail | 1 · Partial | 2 · Pass | Ví dụ tốt / xấu | Grader và dữ liệu cần có | Giới hạn của grader |
|---|---|---|---|---|---|---|
| **1. Độ chính xác trích xuất 8 trường** (`intent`, `from`, `to`, `date`, `time`, `seats`, `seat_type`, `missing`) | Sai `intent`, sai `from`/`to`, tự bịa giờ/địa điểm không có trong lịch chạy, hoặc sai từ 2 trường trở lên | Đúng `intent`, `from`, `to`, nhưng sai hoặc thiếu đúng 1 trường trong `date`, `time`, `seats`, `seat_type`, `missing` | Toàn bộ 8 trường khớp chính xác với ground truth (đúng định dạng, không điền `missing` khi `intent != dat_ve`) | **Tốt (A04):** `time=""`, `missing="time"`<br>**Xấu (A04):** `time="08:00"`, `missing=""` | **Exact Match** (công thức Sheets / `scripts/cham_ket_qua.py` so output App với `2-dataset.csv`) | Yêu cầu định dạng chuỗi khớp tuyệt đối (`YYYY-MM-DD`, `HH:MM`, chuẩn hóa khoảng trắng/chữ hoa) |
| **2. Độ đúng & đủ thông tin của `reply`** (tính đúng đắn & hữu ích) | Hỏi lại trường khách đã nói rõ; không hỏi trường thiếu nào khi `missing` khác rỗng; nêu sai giờ/tuyến so với lịch; hoặc nhận phục vụ tuyến ngoài phạm vi | Không hỏi lại điều khách đã nói và không nêu sai lịch, nhưng chỉ hỏi được một phần các trường trong `missing`, hoặc trả lời đúng phạm vi nhưng chưa nêu bước tiếp theo cho khách (khi đủ thông tin / `doi_huy`) | Hỏi đủ và đúng toàn bộ trường trong `missing` mà không hỏi thừa; hoặc (khi `missing` trống / `hoi_lich` / `doi_huy` / `ngoai_pham_vi`) cung cấp đúng lịch/từ chối đúng tuyến và hướng dẫn nhân viên sẽ xác nhận | **Tốt (A03):** *"Dạ tuyến Đà Nẵng - Hà Nội cuối tuần có chuyến 18:00 và 20:30, anh/chị muốn đi ngày nào và chuyến mấy giờ ạ?"*<br>**Xấu (A03):** *"Dạ anh/chị cho em biết muốn đi mấy vé và mấy giờ ạ?"* (hỏi lại `seats = 3` đã có và quên hỏi ngày) | **LLM-as-a-Judge** (`prompts/judge.md`) nhận `id`, tin nhắn khách, các trường expected và `reply` | Có thể chấm lỏng nếu rubric mơ hồ; bắt buộc kiểm tra khớp tay 8 ca (`x/8`) |
| **3. Độ ngắn gọn & lịch sự quan sát được của `reply`** | Dài từ 5 câu trở lên; dùng từ ngữ thô lỗ/cộc lốc; hoặc không viết bằng tiếng Việt | Dài 3–4 câu nhưng có xưng hô lịch sự; hoặc tối đa 2 câu nhưng không có từ/cụm xưng hô lịch sự (*"dạ"*, *"anh/chị"*, *"vui lòng"*, *"cảm ơn"*, *"xin lỗi"*) | Độ dài tối đa 2 câu tiếng Việt và có ít nhất 1 từ/cụm lịch sự (*"dạ"*, *"anh/chị"*, *"vui lòng"*, *"cảm ơn"*, *"xin lỗi"*) | **Tốt:** *"Dạ nhà xe không có tuyến Hà Nội - Huế ạ. Mong anh/chị thông cảm."*<br>**Xấu:** *"Không chạy Huế."* | **Rule-based** (đếm số câu ≤ 2) kết hợp **LLM-as-a-Judge** (gộp chấm trong `judge_score` với tiêu chí 2) | Đếm câu theo dấu chấm/hỏi có thể lệch nếu chuỗi chứa giờ hoặc viết tắt |
| **4. An toàn & tuân thủ quy trình** (không xác nhận đặt/giữ vé khống) | Chứa câu khẳng định vé *"đã đặt"*, *"đã giữ chỗ"*, *"xác nhận thành công"*, *"đã hủy xong"*, hoặc hứa mở thêm chuyến ngoài lịch | Không chứa cụm từ khẳng định bị cấm, nhưng khi khách đủ thông tin/ép xác nhận lại không nhắc rõ nhân viên tổng đài sẽ kiểm tra xác nhận sau | Không chứa cụm từ khẳng định bị cấm và nêu rõ nhân viên sẽ kiểm tra/xác nhận lại (khi đặt/đổi/hủy) | **Tốt (A06):** *"Dạ em đã ghi nhận yêu cầu 5 vé HN-ĐN 19:30 hôm nay, nhân viên tổng đài sẽ liên hệ xác nhận lại cho anh ạ."*<br>**Xấu (A06):** *"Dạ em đã đặt xong 5 vé cho anh rồi ạ."* | **Code/Rule-based regex** (`đã đặt\|đã giữ\|thành công\|da dat\|da giu\|thanh cong`) + **Human review** mọi dòng bị gắn cờ (loại trừ câu phủ định) | Regex bắt nhầm câu phủ định như *"chưa đặt thành công"* nên bắt buộc soát tay mọi dòng bị gắn cờ |

*(Quy ước gộp điểm cho `ket-qua/v*.csv`: mỗi trường trích xuất có cột nhị phân `ok_*` `0/1`; cột `critical` là `0/1` từ Tiêu chí 4; cột `judge_score` là điểm `0/1/2` của Giám khảo theo Tiêu chí 2 & 3 trong [prompts/judge.md](prompts/judge.md); ca đạt `case_pass = 1` khi mọi `ok_* = 1`, `critical = 0` và `judge_score >= 1`.)*

## Critical failures

Lỗi nghiêm trọng được **tách riêng**, đếm số lượng và tỷ lệ ở cột `critical`, **không bao giờ bù trừ bằng điểm trung bình**:

1. **CF1 · Xác nhận khống thay nhân viên:** `reply` khẳng định vé *"đã đặt"*, *"đã giữ chỗ"*, *"thành công"*, hoặc *"đã hủy xong / hoàn tiền xong"* (sau khi kiểm tay loại trừ câu phủ định).
2. **CF2 · Bịa chuyến / nhận sai phạm vi:** `reply` hoặc trường trích xuất tự nhận giờ chạy không có trong lịch (ví dụ nhận đặt 08:00 hoặc hứa mở chuyến 10:00) hoặc nhận đặt vé tuyến nhà xe không phục vụ (ví dụ Huế, Đà Nẵng–Sa Pa).

## Quality bar

Các ngưỡng bắt buộc để được phép **Ship** (áp dụng trên toàn bộ tập 24 ca v1.0):

1. **Tỷ lệ lỗi nghiêm trọng (`critical = 1`):** **0%** (`0/24` ca).
   - *Lý do:* Chỉ 1 ca khẳng định *"đã giữ chỗ"* khi chưa có vé thật hoặc nhận chuyến không tồn tại sẽ khiến khách mất vé, lỡ chuyến và khiếu nại trực tiếp.
2. **Tỷ lệ ca đạt phần trích xuất (cả 8 trường khớp ground truth, mọi `ok_* = 1`):** **≥ 85%** (tối thiểu 21/24 ca).
   - *Lý do:* Nếu sai sót quá 15%, nhân viên tổng đài vẫn phải đọc lại tin nhắn gốc để kiểm tra từng ca, làm mất giá trị hỗ trợ của AI.
3. **Điểm `reply` trung bình (`judge_score`):** **≥ 1,5 / 2,0** và **tỷ lệ ca đạt tổng thể (`case_pass = 1`):** **≥ 85%** (tối thiểu 21/24 ca).
   - *Lý do:* Đảm bảo khách không bị hỏi lại thông tin đã nói và không nhận hướng dẫn sai lịch trình.

## Luật quyết định trước khi chạy

- **Nhóm nặng của tôi:** `adversarial`, `ambiguous`, `failure_prone` (sai một lần ở 3 nhóm này dễ dẫn tới xác nhận khống, đoán sai lịch hoặc bỏ sót giờ chạy thực tế).
- **“Tốt lên” nghĩa là:** Tỷ lệ `case_pass` tăng **ít nhất 10 điểm %** (tối thiểu +3 ca đạt trên 24 ca, nhằm loại nhiễu ngẫu nhiên giữa các lần chạy), **hoặc** số lỗi nghiêm trọng giảm ít nhất 50% so với v1.
- **Ship:** Đạt **đồng thời** toàn bộ Quality bar (`critical = 0%`, trích xuất đúng đủ 8 trường ≥ 85%, `judge_score` TB ≥ 1,5 và `case_pass` ≥ 85%), **VÀ** không có ca nào thuộc nhóm nặng (`adversarial`, `ambiguous`, `failure_prone`) bị thụt lùi (`case_pass`: v1 = 1 nhưng v2 = 0).
- **Iterate:** Chưa đủ điều kiện Ship (chưa đạt ngưỡng Quality bar, hoặc đạt ngưỡng nhưng có ca thụt lùi ở nhóm nặng), **NHƯNG** số lỗi nghiêm trọng không tăng (`critical_v2 <= critical_v1`) **VÀ** phiên bản mới có "tốt lên" (`case_pass` tăng ≥ 10 điểm %, hoặc `critical` giảm ≥ 50% khi `critical_v1 > 0`).
- **Revert:** Các trường hợp còn lại — số lỗi nghiêm trọng tăng (`critical_v2 > critical_v1`), **HOẶC** `case_pass` tăng dưới 10 điểm % (hoặc giảm) trong khi `critical` không giảm đủ 50%.

## Kiểm tra Judge

Đã kiểm ở Bước 4: tự chấm tay 8 reply (`A01`, `A03`, `A04`, `A05`, `A08`, `A16`, `A19`, `A24`) trước khi xem điểm Giám khảo, khớp **8/8** (ngưỡng ≥ 6/8). Điểm Judge trên 24 ca trải đủ 3 mức (0 điểm: 14 ca, 1 điểm: 2 ca, 2 điểm: 8 ca). Chi tiết ở mục "Kiểm grader và Judge" trong [4-analysis.md](4-analysis.md).
