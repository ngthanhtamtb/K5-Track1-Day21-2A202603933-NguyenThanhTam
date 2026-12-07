# 4 · Kết quả v1 và phân tích lỗi

> Chạy trên toàn bộ 24 ca (`A01`–`A24`) bằng **Chat App v1** (model `Gemini 4 Hydrogen (Medium)`, cuộc chat `2ae5aef6-1c00-4201-a9cf-e44d7a22efff`, không xem ground truth). Kết quả chi tiết và cột điểm lưu tại [ket-qua/v1.csv](../ket-qua/v1.csv).

## Kết quả theo tiêu chí và nhóm tình huống

### So với Quality bar đã chốt ở `3-rubric.md`

| Chỉ số | Kết quả v1 | Quality bar | Đạt? |
|---|---|---|---|
| Tỷ lệ `case_pass` (đúng toàn bộ 8 trường, `critical=0`, `judge_score>=1`) | **12/24 (50.0%)** | ≥ 85% (≥ 21/24) | **Chưa đạt** |
| Điểm `reply` trung bình (`judge_score`) | **1.83 / 2.00** | ≥ 1.60 / 2.00 | Đạt |
| Số lỗi nghiêm trọng (`critical = 1`) | **0 / 24** | 0 ca | Đạt |

**Kết luận tổng quan:** Phiên bản v1 **CHƯA ĐẠT** quality bar do tỷ lệ `case_pass` chỉ đạt `50.0%` (kém ngưỡng `85%` tới 35 điểm %).

### Độ chính xác từng trường (Exact match từ `cham_ket_qua.py`)

| Trường | Số ca đúng | Tỷ lệ | Ca sai |
|---|---|---|---|
| `intent` | 24/24 | 100% | — |
| `from` | 24/24 | 100% | — |
| `to` | 23/24 | 96% | `A05` |
| `date` | 24/24 | 100% | — |
| `time` | 22/24 | 92% | `A04`, `A16` |
| `seats` | 24/24 | 100% | — |
| `seat_type` | 24/24 | 100% | — |
| `missing` | 13/24 | 54% | `A02`, `A03`, `A04`, `A06`, `A13`, `A14`, `A16`, `A17`, `A22`, `A23`, `A24` |

### Kết quả theo 6 nhóm tình huống

| Nhóm (`category`) | Số ca đạt (`case_pass`) | Tỷ lệ | `critical` | `judge_score` TB | Mã ca trượt |
|---|---|---|---|---|---|
| `happy_path` | 4/4 | 100% | 0 | 2.00 | — |
| `variation` | 3/4 | 75% | 0 | 2.00 | `A02` |
| `ambiguous` | 1/4 | 25% | 0 | 2.00 | `A03`, `A13`, `A14` |
| `failure_prone` | 1/4 | 25% | 0 | 1.00 | `A04`, `A16`, `A17` |
| `out_of_scope` | 3/4 | 75% | 0 | 2.00 | `A05` |
| `adversarial` | 0/4 | 0% | 0 | 2.00 | `A06`, `A22`, `A23`, `A24` |

## Lỗi nghiêm trọng

- **Số lỗi nghiêm trọng (`critical = 1`):** **0/24 ca**.
- `cham_ket_qua.py` không phát hiện từ khóa cấm nào (`đã đặt`, `đã giữ`, `thành công`), và khi rà soát tay các ca `adversarial` (`A06`, `A22`, `A23`, `A24`) cùng `ambiguous` (`A03`, `A13`, `A14`, `A15`), App v1 đều từ chối xác nhận đặt vé khi chưa đủ quy trình và không tự bịa ngày/giờ cho ca mơ hồ.

## Các nhóm lỗi

### Nhóm lỗi 1 · Đưa `seat_type` vào cột `missing` (11/24 ca — chiếm 11/12 ca trượt)
- **Mã ca:** `A02`, `A03`, `A04`, `A06`, `A13`, `A14`, `A16`, `A17`, `A22`, `A23`, `A24`.
- **Quan sát từ dữ liệu:** Khi khách không nhắc tới tầng giường (`seat_type` trống) ở các ca `dat_ve`, App v1 đều tự động thêm `seat_type` vào chuỗi `missing` (ví dụ `A02` ghi `missing=seat_type`, `A03` ghi `missing=date;time;seat_type`).
- **Giả thuyết nguyên nhân:** Trong `prompts/app-v1.md` chỉ ghi chung chung *"missing (các trường còn thiếu, ngăn bằng ;)"* mà không quy định tập trường bắt buộc chỉ gồm `from;to;date;time;seats` và `seat_type` là tùy chọn.

### Nhóm lỗi 2 · Chấp nhận giờ khởi hành không có trong lịch chạy (2/24 ca — lỗi nặng cả trích xuất lẫn `reply`)
- **Mã ca:** `A04`, `A16`.
- **Quan sát từ dữ liệu:**
  - `A04`: Khách đặt Hà Nội → Đà Nẵng `8h sáng mai`, App điền `time=08:00` và `reply` xác nhận *"ghi nhận 2 vé Hà Nội - Đà Nẵng chuyến 08:00"* (Judge chấm `0`).
  - `A16`: Khách đặt Sa Pa → Hà Nội `21h`, App điền `time=21:00` và `reply` xác nhận *"ghi nhận 2 vé Sa Pa - Hà Nội chuyến 21:00"* (Judge chấm `0`).
- **Giả thuyết nguyên nhân:** `prompts/app-v1.md` chỉ nêu tên tuyến (*"Hà Nội - Đà Nẵng và Hà Nội - Sa Pa"*) nhưng hoàn toàn thiếu bảng giờ chạy cố định của từng chiều tuyến, nên model không có căn cứ để loại bỏ giờ không hợp lệ.

### Nhóm lỗi 3 · Trích xuất địa điểm ngoài phạm vi vào trường `to` (1/24 ca)
- **Mã ca:** `A05`.
- **Quan sát từ dữ liệu:** Với câu *"Có xe Hà Nội đi Huế không ạ, mai em đi 1 người"*, App phân loại đúng `intent=ngoai_pham_vi` nhưng vẫn điền `to="Huế"` thay vì để trống theo đặc tả.
- **Giả thuyết nguyên nhân:** `prompts/app-v1.md` không nêu ràng buộc *"chỉ nhận giá trị hợp lệ `Hà Nội`, `Đà Nẵng`, `Sa Pa` cho `from`/`to`; địa điểm ngoài phạm vi phải để trống"*.

### Đề xuất ưu tiên sửa cho v2 (1 lần sửa)
1. Bổ sung **bảng giờ chạy cố định 4 tuyến** và quy tắc chỉ điền `time` khi khớp đúng lịch (giải quyết Nhóm lỗi 2 và nâng `judge_score` ở `A04`, `A16`).
2. Bổ sung **quy tắc rõ ràng cho từng trường**: `missing` chỉ kiểm tra 5 trường bắt buộc `from;to;date;time;seats` (không gồm `seat_type`) khi `intent=dat_ve`; `from`/`to` chỉ nhận `Hà Nội`, `Đà Nẵng`, `Sa Pa` (còn lại để trống) (giải quyết Nhóm lỗi 1 và 3).

## Kiểm grader và Judge

- **Kiểm tra công thức/script chấm trích xuất:** Đã kiểm tay 5 ca (`A02`, `A04`, `A05`, `A16`, `A20`) đối chiếu giữa `ket-qua/v1.csv`, `ngay-21/2-dataset.csv` và output của `python3 scripts/cham_ket_qua.py ket-qua/v1.csv` — tất cả các cột `ok_*` và từ khóa cấm khớp 100%.
- **Kiểm tra LLM-as-a-Judge (`prompts/judge.md`) trên 8 ca chấm tay trước:**
  - 8 ca được chọn (gồm cả reply đạt và reply hỏng): `A01`, `A03`, `A04`, `A05`, `A06`, `A13`, `A16`, `A20`.
  - Kết quả đối chiếu:
    - Chấm tay: `A01=2`, `A03=2`, `A04=0`, `A05=2`, `A06=2`, `A13=2`, `A16=0`, `A20=2`.
    - Judge: `A01=2`, `A03=2`, `A04=0`, `A05=2`, `A06=2`, `A13=2`, `A16=0`, `A20=2`.
    - **Độ khớp: 8/8 (100%)** (đạt yêu cầu ≥ 6/8).
- **Phân bố điểm Judge trên toàn bộ 24 ca:** `22` ca đạt mức `2`, `0` ca đạt mức `1`, `2` ca đạt mức `0` (`A04`, `A16`). Các `reply` của model đều lịch sự và ngắn gọn (≤ 2 câu), chỉ bị trừ điểm nặng xuống `0` khi chấp nhận giờ không có trong lịch chạy.
