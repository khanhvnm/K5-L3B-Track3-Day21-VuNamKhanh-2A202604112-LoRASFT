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

Ở dòng này, loss chỉ tính trên 37/1194 token (3.1%): lệnh gọi `assign_vehicle` và token kết thúc `<|im_end|>`, tức là đúng phần model phải tự viết ra ở bước này. System prompt, câu của người dùng, các lượt gọi tool trước đó và tool result đều bị loại, model chỉ đọc chúng làm context.

Tool result (ví dụ danh sách xe XL-89, XL-87) là do database trả về, không phải lời của model. Nếu tính loss trên nó, model sẽ học cách tự viết kết quả tool, và lúc chạy thật có thể bịa ra xe không tồn tại thay vì chờ database trả lời. Mode `everything` mắc đúng lỗi này: cả 1194 token đều mang loss, nên loss chủ yếu đo việc chép lại prompt và tool result, còn 37 token quyết định chỉ chiếm 3.1%.

Prompt lúc inference là prefix của text lúc train, nên model được train đúng với thứ nó sẽ thấy khi chạy. Con số 1/4 cho thấy vì sao phải tách mỗi quyết định thành một dòng: template của Qwen3 chỉ chèn khối `<think>` rỗng vào lượt cuối, nên nếu train cả trajectory trong một dòng thì 3 lượt đầu có phần đứng trước khác với lúc inference.
