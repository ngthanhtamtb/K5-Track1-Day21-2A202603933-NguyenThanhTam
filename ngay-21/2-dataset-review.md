# 2 · Nhật ký soát dataset

Tự giải từng ca trước khi xem ground truth. Ghi rõ ca đã sửa, lý do và kết quả soát chéo theo [Bước 2](../docs/04-dataset.md).

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| A13 | `time = 22:00`, `missing = from` | `time = (trống)`, `missing = from;time` | Khách chỉ nói "đi Sa Pa tối mai", thiếu điểm đi `from` nên chưa xác định được tuyến và không thể tự suy ra giờ `22:00`. |
| A16 | `time = 21:00`, `missing = (trống)` | `time = (trống)`, `missing = time` | Tuyến Sa Pa → Hà Nội chỉ có chuyến `13:00` và `22:00`, không có chuyến `21:00` (21:00 là của tuyến Hà Nội → Đà Nẵng). |
| A18 | `missing = seat_type` hoặc ghi thiếu trường | `missing = (trống)` | `intent` là `doi_huy` nên theo đặc tả `missing` luôn phải để trống (chỉ điền `missing` khi `intent = dat_ve`). |
| A20 | `intent = dat_ve` | `intent = ngoai_pham_vi` | Nhà xe chỉ chạy HN ↔ ĐN và HN ↔ SP, không có tuyến chạy thẳng Đà Nẵng → Sa Pa nên thuộc `ngoai_pham_vi`. |

## Soát chéo 5 ca với bạn cùng bàn

- **5 ca đã chọn để soát chéo:** `A03`, `A05`, `A16`, `A20`, `A24`.
- **Kết quả đối chiếu:**
  - Trùng khớp hoàn toàn 4/5 ca (`A03`, `A05`, `A16`, `A24`).
  - **Điểm bất đồng ở ca `A20`:** Ban đầu người soát chéo phân vân giữa `dat_ve` (vì có điểm đi Đà Nẵng và điểm đến Sa Pa đều thuộc 3 thành phố của nhà xe) và `ngoai_pham_vi`. Sau khi đối chiếu lại bảng lịch chạy cố định ở đặc tả, cả hai thống nhất chốt `ngoai_pham_vi` vì nhà xe không có tuyến chạy thẳng Đà Nẵng → Sa Pa.

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- Không giữ ca mơ hồ chưa chốt đáp án (`NEEDS_REVIEW`).
- Bổ sung làm rõ trong nguyên tắc đối chiếu đặc tả:
  1. Tuyến chỉ hợp lệ khi khớp đúng một trong 4 cặp chiều chạy cố định (`HN↔ĐN`, `HN↔SP`), các cặp ghép chéo như `Đà Nẵng → Sa Pa` được xếp vào `ngoai_pham_vi`.
  2. Khi khách hỏi/đặt nhưng thiếu `from` hoặc `to`, không tự suy diễn giờ chạy cho `time` dù khách có nói "tối/sáng".
