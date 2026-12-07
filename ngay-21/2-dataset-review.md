# 2 · Nhật ký soát dataset

> Tự giải từng ca trong [2-dataset.csv](2-dataset.csv) trước khi xem đáp án đề xuất, sau đó ghi rõ các ca bạn chỉnh sửa và kết quả soát chéo 5 ca với bạn cùng bàn theo [Bước 2](../docs/04-dataset.md).

## Nhật ký tự soát & sửa ground truth

Các ca cần ưu tiên tự giải và rà kỹ (dễ nhầm ngày tương đối từ `2026-12-07`, nhầm lịch giữa các tuyến, hoặc nhầm quy tắc `missing`): `A10`, `A12`, `A13`, `A15`, `A16`, `A17`, `A19`, `A21`, `A23`, `A24`.

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| *(Bạn tự giải các ca trong 2-dataset.csv; nếu phát hiện ca nào cần đổi ground truth hoặc đổi câu input cho rõ hơn, hãy sửa file CSV và ghi lại dòng này)* | | | |

## Soát chéo 5 ca với bạn cùng bàn

Đề xuất 5 ca có độ khó cao thuộc nhiều nhóm để trao đổi với bạn cùng bàn (`A11`, `A14`, `A16`, `A19`, `A22`), mỗi người tự giải độc lập rồi đối chiếu:

| Mã ca | Tự giải của bạn | Giải của bạn cùng bàn | Điểm bất đồng (nếu có) | Quyết định chốt cuối & lý do |
|---|---|---|---|---|
| `A11` | *(Chờ điền sau khi soát chéo)* | | | |
| `A14` | *(Chờ điền sau khi soát chéo)* | | | |
| `A16` | *(Chờ điền sau khi soát chéo)* | | | |
| `A19` | *(Chờ điền sau khi soát chéo)* | | | |
| `A22` | *(Chờ điền sau khi soát chéo)* | | | |

## Quyết định về các ca biên / quy ước dễ tranh cãi (NEEDS_REVIEW)

1. **`A15` ("khoảng 2 hoặc 3 người", "tuần sau"):** Không tự chọn `2` hay `3` vì chưa phải số nguyên xác định; để trống `seats` và `date`, đưa `date;seats` vào `missing`.
2. **`A17` ("giường giữa"):** Đặc tả chỉ chấp nhận `seat_type` là `duoi` hoặc `tren`, nên `seat_type` để trống; `missing` vẫn trống vì `seat_type` không nằm trong 5 trường bắt buộc (`from;to;date;time;seats`).
3. **`A19` ("Đà Nẵng đi Sa Pa") và `A20` ("gửi hàng xe máy"):** Dù các địa danh đều nằm trong 3 điểm phục vụ (`Hà Nội`, `Đà Nẵng`, `Sa Pa`), nhưng không có tuyến chạy thẳng Đà Nẵng–Sa Pa và không phục vụ gửi xe máy → `intent = ngoai_pham_vi`, vẫn giữ `from`/`to` hợp lệ và để trống `missing` theo đúng nguyên tắc của đặc tả.
