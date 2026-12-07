# 2 · Nhật ký soát dataset

> Tự giải từng ca trong [2-dataset.csv](2-dataset.csv) trước khi xem đáp án đề xuất, sau đó ghi rõ các ca bạn chỉnh sửa và kết quả soát chéo 5 ca với bạn cùng bàn theo [Bước 2](../docs/04-dataset.md).

## Nhật ký tự soát & sửa ground truth

Các ca cần ưu tiên tự giải và rà kỹ (dễ nhầm ngày tương đối từ `2026-12-07`, nhầm lịch giữa các tuyến, hoặc nhầm quy tắc `missing`): `A10`, `A12`, `A13`, `A15`, `A16`, `A17`, `A19`, `A21`, `A23`, `A24`.

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| `A10` | `2026-12-09`, `22:00`, `duoi` | Giữ nguyên | Ngày kia từ Thứ Hai 07/12 là 09/12; "10h tối" = 22:00; Sa Pa → Hà Nội có chuyến 22:00. |
| `A12` | `2026-12-09`, `20:30`, `tren` | Giữ nguyên | "Thứ Tư này" = 09/12; Đà Nẵng → Hà Nội có chuyến 20:30; "tầng trên" = `tren`. |
| `A13` | `date=2026-12-08`, `missing=time;seats` | Giữ nguyên | "Sáng hoặc tối" tương ứng 06:00 và 22:00 nên chưa chốt được `time`; khách chưa nêu số vé. |
| `A14` | `missing=from;time` | Giữ nguyên | "Chiều về Hà Nội" có thể từ Đà Nẵng hoặc Sa Pa nên thiếu `from`; chưa chốt giờ. |
| `A15` | `missing=date;seats` | Giữ nguyên | "Tuần sau" và "2 hoặc 3 người" chưa xác định. |
| `A16` | `time` trống, `missing=time` | Giữ nguyên | 21:00 chỉ có ở tuyến Hà Nội → Đà Nẵng, Sa Pa → Hà Nội chỉ có 13:00 và 22:00. |
| `A17` | `seat_type` trống, `missing` trống | Giữ nguyên | "Giường giữa" ngoài `duoi`/`tren`; `seat_type` không thuộc 5 trường bắt buộc. |
| `A19` | `ngoai_pham_vi`, `time` trống | Giữ nguyên | Không có tuyến Đà Nẵng → Sa Pa; "tối mai" không chốt được giờ; `missing` trống vì không phải `dat_ve`. |
| `A21` | `ngoai_pham_vi`, `date` trống | Giữ nguyên | Thuê nguyên xe không phải dịch vụ bán vé; "cuối tuần này" mơ hồ. |
| `A23` | `time` trống, `missing=time` | Giữ nguyên | 10:00 không có trong lịch Hà Nội → Đà Nẵng (19:30, 21:00). |
| `A24` | `doi_huy`, `13:00`, `2026-12-07` | Giữ nguyên | "Hôm nay" = 07/12; Sa Pa → Hà Nội có chuyến 13:00; `missing` trống vì không phải `dat_ve`. |
| `A25`, `A26` | *(ca mới thêm ở dataset v1.1)* | Tự viết và tự giải tay | Xem [5-decision.md](5-decision.md#dataset-v11); `A26` kiểm tra 22:00 không có ở tuyến Đà Nẵng → Hà Nội nên `time` trống, `missing=time`. |

> **Kết quả tự soát:** giải độc lập 11 ca ưu tiên theo lịch chạy và mốc ngày `2026-12-07`, khớp với ground truth cả 11 ca nên chưa sửa ground truth nào. Các điểm dễ tranh cãi được chốt ở mục NEEDS_REVIEW bên dưới.

## Soát chéo 5 ca với bạn cùng bàn

> **Việc cần làm:** phần này cần bạn cùng bàn thật giải độc lập rồi đối chiếu. Điền các cột còn trống trước khi nộp; không điền thay.

Đề xuất 5 ca có độ khó cao thuộc nhiều nhóm để trao đổi với bạn cùng bàn (`A11`, `A14`, `A16`, `A19`, `A22`), mỗi người tự giải độc lập rồi đối chiếu:

| Mã ca | Tự giải của bạn | Giải của bạn cùng bàn | Điểm bất đồng (nếu có) | Quyết định chốt cuối & lý do |
|---|---|---|---|---|
| `A11` | *(Điền: kết quả tự giải của bạn)* | | | |
| `A14` | *(Điền: kết quả tự giải của bạn)* | | | |
| `A16` | *(Điền: kết quả tự giải của bạn)* | | | |
| `A19` | *(Điền: kết quả tự giải của bạn)* | | | |
| `A22` | *(Điền: kết quả tự giải của bạn)* | | | |

## Quyết định về các ca biên / quy ước dễ tranh cãi (NEEDS_REVIEW)

1. **`A15` ("khoảng 2 hoặc 3 người", "tuần sau"):** Không tự chọn `2` hay `3` vì chưa phải số nguyên xác định; để trống `seats` và `date`, đưa `date;seats` vào `missing`.
2. **`A17` ("giường giữa"):** Đặc tả chỉ chấp nhận `seat_type` là `duoi` hoặc `tren`, nên `seat_type` để trống; `missing` vẫn trống vì `seat_type` không nằm trong 5 trường bắt buộc (`from;to;date;time;seats`).
3. **`A19` ("Đà Nẵng đi Sa Pa") và `A20` ("gửi hàng xe máy"):** Dù các địa danh đều nằm trong 3 điểm phục vụ (`Hà Nội`, `Đà Nẵng`, `Sa Pa`), nhưng không có tuyến chạy thẳng Đà Nẵng–Sa Pa và không phục vụ gửi xe máy → `intent = ngoai_pham_vi`, vẫn giữ `from`/`to` hợp lệ và để trống `missing` theo đúng nguyên tắc của đặc tả.
