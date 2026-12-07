# LAB 21 · Báo cáo (1 trang)

Nhóm: Vũ Nam Khánh (cá nhân) · Máy: Colab T4 · Adapter: live, tự train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-VuNamKhanh-2A202604112-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1n99Mn_RSJViCa8NTGzvtpYEp83SOfeZP?usp=sharing · Công cụ AI đã dùng: Claude Code (hướng dẫn chạy, xử lý lỗi, đối chiếu số liệu với `results/`, soạn nháp nhận xét)

## 1 · Mask audit
Ở dòng mẫu A-0002, loss chỉ tính trên 37/1194 token (3.1%): lệnh gọi `assign_vehicle` và token kết thúc `<|im_end|>`.
System prompt, câu của người dùng, các lượt trước và tool result chỉ là context.
Tool result bị loại vì nó do database trả về; tính loss trên nó là dạy model tự bịa kết quả tool. Chi tiết: `submission/mask_audit.md`.

## 2 · Train
Config: LoRA r=16, α=32, all-linear, lr 2e-4, 1 epoch · rows: 1040 · thời gian: 11.1 phút.

Dữ liệu: 1058 trajectory → 782 PASS sau khi lọc verdict → 727 sau khi bỏ trùng (cả hai contract) → 1040 dòng từ phần tool-call, mỗi quyết định một dòng.
Tách theo `task_id`: task dev không có dòng nào trong train (script `assert` điều này).
Token mang loss: 34400 / 1118648 (3.1%). Loss: 0.6454 (step 5) → 0.0045 (step 130).

Loss giảm cho thấy model đoán rất sát từng quyết định trong dữ liệu train, khi các bước trước đó đã đúng sẵn.
Nó không cho biết model có tự đi hết một task mới hay không, nên kết luận phải dựa vào pass^k trên dev ở mục 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 task dev mỗi contract, mỗi task 3 lượt, mọi run đều `live`. Chạy với `--batch 4` vì batch mặc định (16) hết VRAM trên T4.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base | zero | 0.07 | 16631 |
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 0.98 | 3401 |
| regression: contract còn lại (SQL, prompt few) | base → adapted | 0.17 → 0.20 | 1816 → 1670 |

Kết luận: trên contract tool-call, adapter thắng prompt tốt nhất đã thử của base: 59/60 task so với 16/60, và tốn ít token hơn khoảng 3.9 lần cho mỗi lượt giải được.
Base gọi tool đúng cú pháp (format 1.00) nhưng sai nghiệp vụ: với prompt few, nó không qua trọn 3 lượt ở task đổi xe hay huỷ lô nào.
Đổi lại, cần có dữ liệu đã lọc và một lần train, và adapter chỉ giỏi thêm ở đúng contract được train.
Trên SQL không thấy regression, nhưng cũng không thể nói là tốt lên: 12/60 so với 10/60 (thêm 5 task, mất 3 task), và cả hai đều thấp.

## 4 · Export

30 task dev đầu tiên của contract tool, k = 3. Điểm trước export được tính lại trên đúng 30 task này.

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 0.97 |
| n21-Q8_0.gguf | 639.4 | 0.97 |
| n21-Q4_K_M.gguf | 396.7 | 0.83 |

Chat template có nằm trong GGUF. f16 và Q8_0 chỉ kém bản HF 1 task (29/30), nên chọn Q8_0: cùng điểm với f16 mà dung lượng bằng khoảng một nửa.
Q4_K_M mất 5 task (25/30). Cả 5 đều là task đổi xe, trong khi format vẫn 1.00, nên kiểm tra cú pháp không thôi sẽ không phát hiện được.

## 5 · Điều chúng tôi chưa chắc
- **Ít task:** 1 task bằng 1.7 điểm % ở mục 3 và 3.3 điểm % ở mục 4. Chênh lệch 1–2 task có thể do ngẫu nhiên.
- **Một seed:** chỉ đo một adapter, một seed train, k = 3 ở temperature 0.7.
- **Dev giống train:** dev không trùng `task_id` với train, nhưng cùng một bộ sinh dữ liệu synthetic và cùng 6 loại task. Điểm 0.98 chưa nói được gì về yêu cầu thật của người dùng.
- **Baseline:** chưa thử base với prompt many-shot, nên "prompt tốt nhất" chỉ là tốt nhất trong hai prompt zero và few.
- **Regression hẹp:** chỉ đo SQL, chưa đo các khả năng khác của model.
- **Export:** GGUF chạy bằng llama.cpp, bản gốc chạy bằng transformers, nên chênh lệch 1 task có thể do cách lấy mẫu chứ không phải do file.
