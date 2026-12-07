# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Hoàng Tùng (2A202603481) · Máy: Colab T4 High-RAM · Adapter: live do cá nhân train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NguyenHoangTung-2A202603481-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1bz5i-1gMagnLUFFyYG27HajYcZ2oAzHo?usp=sharing · Công cụ AI đã dùng: Antigravity (Gemini)

## 1 · Mask audit
Ở mode `decision`, chỉ 37 / 1194 token (3.1%) được tính loss, đúng vào quyết định gọi tool cuối cùng (`<tool_call>…</tool_call><|im_end|>`). Toàn bộ system prompt, lịch sử hội thoại và `<tool_response>` bị loại khỏi loss vì tool result là đầu ra của môi trường/SQLite chứ không phải của model; tính loss lên nó sẽ dạy model tự bịa kết quả. Prompt lúc inference khớp hoàn toàn dạng prefix với text lúc train (`prompt_alignment_ok = True`).

## 2 · Train
Config: `r=16`, `α=32`, `target_modules=all-linear`, `lr=2e-4`, `epochs=1.0`, `effective_batch=8`, contract `tool` (`10,092,544` tham số trainable) · rows: 1040 (supervised 3.1% tokens, split theo `task_id` không rò rỉ dev) · thời gian: 11.6 phút.
Train loss giảm từ đầu xuống trung bình `0.0575` (step cuối `0.0035`), nhưng loss thấp chỉ cho thấy model khớp tập train chứ không chứng minh nó gọi đúng chuỗi tool trên dev task chưa từng thấy, nên phải đánh giá bằng bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, 60 dev tasks mỗi contract)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 (0.2667) | 13929 |
| adapted | zero | 0.95 (0.9500) | 3444 |
| regression: contract còn lại (SQL) | base → adapted (few) | 0.18 → 0.23 (0.1833 → 0.2333, Δ = +0.05) | 1682 → 1366 |

Kết luận: LoRA SFT trên `Qwen3-0.6B` thắng áp đảo prompt mạnh nhất của base (`few-shot`) trên contract `tool` (`pass^3` tăng từ `0.27` lên `0.95`, tức `+0.6833`) đồng thời giảm hơn 4 lần chi phí token cho mỗi lượt giải đúng (`13929` → `3444` tokens/solved) do không cần nhồi ví dụ vào prompt. Trên contract không được train (`sql`), không xảy ra regression mà `pass^3` còn tăng nhẹ `+0.05` (`0.18` → `0.23`, format tuân thủ tăng từ `0.65` lên `0.84`).

## 4 · Export (30 dev tasks đầu tiên, k = 3)
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.9667 |
| `n21-f16.gguf` | 1198.2 | 0.9667 |
| `n21-Q8_0.gguf` | 639.4 | 0.9667 |
| `n21-Q4_K_M.gguf` | 396.7 | 0.9333 |

Export sang GGUF giữ nguyên chat template bên trong file (`template_in_gguf = true`) và chấm trên cùng 30 dev tasks (`same_task_ids = true`). Bản `f16` và `Q8_0` không mất điểm nào so với bản HF (`0.9667`), riêng `Q4_K_M` giảm dung lượng ~3 lần (còn 396.7 MB) và chỉ giảm nhẹ `0.0334` (`0.9333`).

## 5 · Điều chúng tôi chưa chắc
Phép đo được chạy trên một seed cố định (`seed=21`), số lượng dev task là 60 cho bước 3 và 30 cho bước 4 với `k=3` trên môi trường dữ liệu synthetic LogiX-VN nên chưa đại diện hết cho các tình huống thực tế nhiều nhiễu hơn. Ngoài ra, chưa chạy thêm `--many` (many-shot) cho base và chưa kiểm tra độ ổn định của kết quả khi đổi seed hoặc nhiệt độ sampling khác.
