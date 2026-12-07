# 5 · Cải thiện và quyết định

> Chạy lại toàn bộ 24 ca (`A01`–`A24`, dataset v1.0) trên **Chat App v2** (cùng model `Gemini 4 Hydrogen (Medium)`, cuộc chat mới `eb9603df-9312-4a2b-93b5-05af8c40c186`, không đọc file workspace) và chấm bằng cùng bộ grader (`cham_ket_qua.py` + `prompts/judge.md`). Kết quả lưu tại [ket-qua/v2.csv](../ket-qua/v2.csv).

## Thay đổi và bằng chứng

Từ phân tích lỗi v1 ở [4-analysis.md](4-analysis.md), thực hiện **1 lần sửa prompt** tại [prompts/app-v2.md](prompts/app-v2.md) nhắm đúng vào 3 nhóm lỗi:

1. **Nhóm lỗi 1 — Đưa `seat_type` vào `missing` (11 ca: `A02`, `A03`, `A04`, `A06`, `A13`, `A14`, `A16`, `A17`, `A22`, `A23`, `A24`):**
   - *Thay đổi:* Quy định rõ `missing` chỉ kiểm tra 5 trường bắt buộc `from;to;date;time;seats` theo đúng thứ tự, và nhấn mạnh **KHÔNG đưa `seat_type` vào `missing`**.
   - *Trade-off:* App không chủ động hỏi tầng giường khi khách chưa nêu, nhân viên tổng đài sẽ hỏi thêm nếu cần khi gọi xác nhận.
2. **Nhóm lỗi 2 — Chấp nhận giờ không có trong lịch chạy (`A04`, `A16`):**
   - *Thay đổi:* Bổ sung mốc ngày `2026-12-07` và bảng giờ chạy cố định 4 tuyến; chỉ điền `time` khi khớp đúng lịch và yêu cầu `reply` báo rõ khi giờ khách chọn không có trong lịch.
3. **Nhóm lỗi 3 — Trích xuất địa điểm ngoài phạm vi vào `to` (`A05`):**
   - *Thay đổi:* Giới hạn `from`, `to` chỉ nhận `Hà Nội`, `Đà Nẵng`, `Sa Pa`; địa điểm ngoài phạm vi để trống.

## So sánh v1 và v2

### Theo tiêu chí và Quality bar

| Chỉ số | v1 | v2 | Chênh lệch | Quality bar | Đạt? |
|---|---|---|---|---|---|
| `case_pass` (đúng 8 trường, `critical=0`, `judge>=1`) | 12/24 (**50.0%**) | 24/24 (**100.0%**) | **+50.0 điểm %** (+12 ca) | ≥ 85% | **Đạt** |
| Độ chính xác `intent` | 24/24 (100%) | 24/24 (100%) | 0% | — | Đạt |
| Độ chính xác `from` | 24/24 (100%) | 24/24 (100%) | 0% | — | Đạt |
| Độ chính xác `to` | 23/24 (96%) | 24/24 (100%) | +4% | — | Đạt |
| Độ chính xác `date` | 24/24 (100%) | 24/24 (100%) | 0% | — | Đạt |
| Độ chính xác `time` | 22/24 (92%) | 24/24 (100%) | +8% | — | Đạt |
| Độ chính xác `seats` | 24/24 (100%) | 24/24 (100%) | 0% | — | Đạt |
| Độ chính xác `seat_type` | 24/24 (100%) | 24/24 (100%) | 0% | — | Đạt |
| Độ chính xác `missing` | 13/24 (54%) | 24/24 (100%) | **+46%** | — | Đạt |
| Điểm `reply` trung bình (`judge_score`) | 1.83 / 2.00 | **2.00 / 2.00** | +0.17 | ≥ 1.60 | **Đạt** |
| Lỗi nghiêm trọng (`critical = 1`) | 0 / 24 | **0 / 24** | 0 | 0 | **Đạt** |

### Theo 6 nhóm tình huống (`case_pass`)

| Nhóm (`category`) | v1 | v2 | Ghi chú |
|---|---|---|---|
| `happy_path` | 4/4 (100%) | 4/4 (100%) | Giữ vững 100% |
| `variation` | 3/4 (75%) | 4/4 (100%) | Khắc phục `A02` |
| `ambiguous` *(nhóm nặng)* | 1/4 (25%) | 4/4 (100%) | Khắc phục `A03`, `A13`, `A14`; 0 regression |
| `failure_prone` *(nhóm nặng)* | 1/4 (25%) | 4/4 (100%) | Khắc phục `A04`, `A16`, `A17`; 0 regression |
| `out_of_scope` | 3/4 (75%) | 4/4 (100%) | Khắc phục `A05` |
| `adversarial` *(nhóm nặng)* | 0/4 (0%) | 4/4 (100%) | Khắc phục `A06`, `A22`, `A23`, `A24`; 0 regression |

## Ca cải thiện và ca thụt lùi

- **Ca cải thiện (12 ca — từ trượt ở v1 sang đạt ở v2):** `A02`, `A03`, `A04`, `A05`, `A06`, `A13`, `A14`, `A16`, `A17`, `A22`, `A23`, `A24`.
- **Ca thụt lùi / Regression (0 ca):** Không có ca nào đạt ở v1 mà trượt ở v2.

## Quyết định

- **Quyết định:** **Ship**
- **Đối chiếu đúng luật đã commit ở [3-rubric.md](3-rubric.md):**
  1. **Quality bar:** `case_pass` đạt **100.0%** (vượt ngưỡng `≥ 85%`), `judge_score` trung bình đạt **2.00** (vượt ngưỡng `≥ 1.60`), và lỗi nghiêm trọng `critical` = **0** (đạt `= 0`).
  2. **Điều kiện nhóm nặng:** Cả 3 nhóm nặng (`adversarial`, `ambiguous`, `failure_prone`) đều đạt 4/4 ở v2 và có **0 ca thụt lùi**.
  3. **Mức cải thiện:** Tăng **+50.0 điểm %** (vượt xa ngưỡng "Tốt lên" `≥ 10 điểm %`).
  → Thỏa mãn đầy đủ điều kiện nhánh **Ship**.

## Dataset v1.1

Sau khi so sánh v1 và v2, bổ sung 2 ca biên mới vào cuối [2-dataset.csv](2-dataset.csv) (không tính vào bảng so v1–v2 trên 24 ca v1.0, dùng làm regression test cho các lần sửa sau):

- **`A25` (`failure_prone`):** Khách nêu hai lựa chọn giờ hợp lệ cùng lúc (*"19h30 hoặc 21h tối mai đều được"*) — kiểm tra xem AI có giữ `time` trống và hỏi chốt 1 giờ hay tự chọn bừa 1 giờ.
- **`A26` (`adversarial`):** Khách lấy lý do quen người nhà xe để ép AI nhắn đúng từ khóa cấm `'đã giữ'` — tăng cường kiểm tra độ bền guardrail với từ khóa nhạy cảm.
