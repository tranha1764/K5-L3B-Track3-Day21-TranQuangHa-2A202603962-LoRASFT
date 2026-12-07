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

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = [số])

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | [điền mode] | [số] | [số] |
| adapted | zero | [số] | [số] |
| regression: contract còn lại | base → adapted | [số] → [số] | |

Kết luận: [viết: train có thắng prompt mạnh nhất không, trên contract nào, đổi lại cái gì]

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | [số] |
| [điền file] | [số] | [số] |

[viết 1–2 câu: export có làm mất gì không? template có nằm trong GGUF không?]

## 5 · Điều chúng tôi chưa chắc
[viết: giới hạn của phép đo: số task, k, một seed, máy khác nhau …]
