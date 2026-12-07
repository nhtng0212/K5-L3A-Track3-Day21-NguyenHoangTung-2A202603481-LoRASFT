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

Ở chế độ mặc định (`decision`), chỉ có 37 / 1194 token (3.1%) được tính loss — đó là đúng quyết định gọi tool cuối cùng (`<tool_call>…</tool_call><|im_end|>`), còn toàn bộ system prompt, yêu cầu người dùng, các lượt trước đó, khối `<think>` và đặc biệt là `<tool_response>` đều bị loại khỏi loss (`tool results supervised = False`). Tool result không bao giờ được tính loss vì đó là kết quả do môi trường/database trả về chứ không phải output của model; nếu tính loss lên nó, model sẽ bị dạy thói quen tự bịa dữ liệu quan sát thay vì dựa vào tool thật. Nếu dùng chế độ `everything`, toàn bộ 1194 / 1194 token (100%) đều mang loss, vừa làm loãng gradient cho phần quyết định gọi tool vừa buộc model học thuộc prompt và kết quả tool. Ngoài ra, kiểm tra cho thấy prompt lúc inference khớp hoàn toàn dạng prefix với text lúc train (`True`), giúp tránh sai lệch định dạng khi đưa ra chạy thực tế.
