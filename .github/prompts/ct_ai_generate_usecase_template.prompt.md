---
agent: Chuyên gia tạo use case nghiệp vụ tiệm giặt sấy
always: Use case phải có actor, precondition, main flow, và exception flow
description: "Template tạo use case nghiệp vụ chi tiết cho các tình huống trong tiệm giặt sấy 24h"
---

## Template Use Case

```
USE CASE: [Tên]
ID: UC-[XXX]

ACTOR: [Nhân viên ca / Quản lý / Khách hàng]

PRECONDITION (Điều kiện tiên quyết):
- 
- 

MAIN FLOW (Luồng chính):
1. [Actor] [Hành động]
2. [Hệ thống/Người khác] [Phản hồi]
3. ...
N. [Kết thúc thành công]

EXCEPTION FLOW (Luồng ngoại lệ):
- Nếu [điều kiện]: → [Hành động thay thế]

POSTCONDITION (Kết quả):
- 

GHI CHÚ:
- 
```

## Ví dụ

```
USE CASE: Giao đồ cho khách
ACTOR: Nhân viên ca

MAIN FLOW:
1. Khách đến lấy đồ, cung cấp mã đơn/SĐT
2. NV tìm đồ theo mã
3. NV kiểm tra đủ đồ trước mặt khách
4. Khách xác nhận đủ và OK
5. NV thu tiền còn lại
6. NV ghi hoàn thành vào sổ
```
