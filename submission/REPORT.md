# LAB 21 · Báo cáo (1 trang)

Nhóm: Trần Quang Hà (cá nhân) · Máy: Colab T4 · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-TranQuangHa-2A202603962-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/19pNFHK065YNO70OrnY72_naOTeI8DD1l?usp=sharing · Công cụ AI đã dùng: Antigravity (Gemini)

## 1 · Mask audit
Trong chế độ `decision`, loss chỉ được tính trên đúng 37 / 1,194 token (3.1%) của quyết định cuối (`<tool_call>` gọi `assign_vehicle` cho tới `<|im_end|>`), còn system prompt, tool schemas, câu hỏi user, khối `<think>\n\n</think>` và toàn bộ `<tool_response>` đều bị loại (`tool results supervised = False`). Kết quả tool bị loại khỏi loss vì đó là phản hồi của môi trường/CSDL thật chứ không phải lời model sinh ra; tính loss lên nó (như mode `everything` 1,194 / 1,194 token) sẽ dạy model tự bịa observation. Ngoài ra, prompt inference là prefix của text train (`True`), còn render cả trajectory 1 lần chỉ khớp 1/4 lượt nên phải tách mỗi quyết định thành 1 dòng riêng.

## 2 · Train
Config: LoRA r=16, α=32, dropout=0.05, target_modules=all-linear (10,092,544 tham số trainable = 1.67%), lr=2e-4 (cosine, warmup 10), effective_batch=8, 1 epoch (130 bước, fp16 trên Tesla T4), contract A (`tool`) · rows: 1,040 (phễu: 1,058 trajectory → 782 PASS → 727 sau khử trùng → 1,040 dòng quyết định; 3.08% token được tính loss; tách theo `task_id` chỉ lấy tập `train`, `assert_no_leak` đảm bảo 0 task `dev` lọt vào train) · thời gian: 10.9 phút (656.2 giây).
Loss giảm nhanh từ 0.6462 (bước 5) xuống 0.0039 (bước 130), cho thấy adapter khớp rất sát dữ liệu huấn luyện. Tuy nhiên không dùng loss để kết luận chất lượng hay chọn adapter, vì loss gần 0 chỉ phản ánh mức khớp token trên tập train chứ không chứng minh model gọi đúng tool, tuân thủ quy tắc vận hành và không overfit trên các task dev chưa từng thấy.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, 30 task/contract)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.37 | 10599 |
| adapted | zero | 1.00 | 2986 |
| regression: contract còn lại (sql, few) | base → adapted | 0.13 → 0.13 | 2271 → 2543 |

Kết luận: LoRA SFT thắng áp đảo prompt tốt nhất của base (`few`-shot, 4 ví dụ) trên contract A (`tool`): `pass^k` tăng từ 0.37 lên 1.00 (90/90 lượt đều PASS trên 30 dev task) đồng thời giảm chi phí từ 10,599 xuống 2,986 token/task giải được (rẻ hơn ~3.55× do không phải gửi kèm 4 ví dụ trong prompt ở mỗi bước và không lãng phí token cho lượt hỏng). Trên contract B (`sql`, không được train), adapter không làm tụt `pass^k` (giữ nguyên 0.13 → 0.13, `delta = 0.0`, format tăng 0.66 → 0.86), đổi lại `pass^1` giảm rất nhẹ từ 0.22 xuống 0.20 và `tokens / solved` tăng nhẹ từ 2,271 lên 2,543.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | [số] |
| [điền file] | [số] | [số] |

[viết 1–2 câu: export có làm mất gì không? template có nằm trong GGUF không?]

## 5 · Điều chúng tôi chưa chắc
[viết: giới hạn của phép đo: số task, k, một seed, máy khác nhau …]
