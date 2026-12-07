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

Trong tổng số 1194 token, chỉ 37 token (~3%) thuộc quyết định cuối cùng của Assistant (khối `<tool_call>…</tool_call><|im_end|>`) được tính loss. 1157 token còn lại (~97%) bị mask vì chỉ là ngữ cảnh đầu vào: system prompt, câu của user, dữ liệu `<tool_response>`, và cả 69 token tool call của chính assistant ở các lượt trước (mode `all-assistant` có 106 token, trừ đi 37). Các lượt trước đó đã được học ở dòng riêng của chúng.

`<tool_response>` không được tính loss vì nội dung này do database/hệ thống bên ngoài trả về chứ không phải do model viết ra. Nếu ép model học phần này, lúc chạy thực tế thay vì dừng lại chờ kết quả thật từ tool, model sẽ tự bịa (hallucinate) ra `<tool_response>` giả để tự trả lời.

Nếu dùng mode `everything` (1194/1194 token, kể cả tool result), phần lớn gradient sẽ dồn vào việc học thuộc system prompt và dữ liệu JSON thô của database, làm loãng tín hiệu học của 37 token quyết định (chỉ chiếm 3%), khiến model học vẹt ngữ cảnh thay vì học cách gọi đúng công cụ.

Nếu render cả trajectory 4 bước thành một chuỗi, chỉ 1/4 lượt có prompt lúc inference là prefix của text train. Lý do là chat template của Qwen3 chỉ gắn khối `<think></think>` rỗng vào lượt assistant cuối, trong khi prompt lúc inference luôn có khối này; các lượt giữa vì vậy được học sau một ngữ cảnh mà model không bao giờ thấy khi chạy thật (lệch train–inference). Tách mỗi quyết định thành một dòng thì quyết định nào cũng là lượt cuối, nên prompt luôn là prefix (script kiểm tra: `True`).
