# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Trong chế độ `decision`, loss chỉ được tính trên đúng 37 / 1,194 token (3.1%) của quyết định cuối cùng (`<tool_call>` gọi `assign_vehicle` cho tới token dừng `<|im_end|>` để model học biết dừng), còn toàn bộ system prompt, 6 tool schemas, câu hỏi người dùng, các lượt trước, khối `<think>\n\n</think>` và phần `<tool_response>` đều bị loại khỏi loss (`labels = -100`). Kết quả trả về của tool (`<tool_response>`) tuyệt đối không được tính loss vì đó là dữ liệu phản hồi từ môi trường và cơ sở dữ liệu thật chứ không phải phát ngôn của model. Nếu huấn luyện bằng chế độ `everything` (tính loss trên toàn bộ 1,194 / 1,194 token, bao gồm cả tool result), model sẽ bị dạy học thuộc đề bài và tự bịa (hallucinate) kết quả quan sát từ tool thay vì chờ hệ thống thực thi. Ngoài ra, prompt lúc inference khớp hoàn toàn làm prefix của văn bản training (`True`), trong khi render cả trajectory một lần chỉ khớp 1/4 lượt (do chat template của Qwen3 chỉ chèn khối `<think>\n\n</think>` rỗng ở lượt assistant cuối cùng), nên bắt buộc phải tách mỗi quyết định thành một dòng huấn luyện riêng.
