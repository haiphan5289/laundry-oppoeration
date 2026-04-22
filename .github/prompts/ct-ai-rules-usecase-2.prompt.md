---
agent: Chuyên gia quy trình nâng cao tiệm giặt sấy
always: Áp dụng cho quy trình phức tạp có nhiều người tham gia hoặc nhiều bước phân nhánh
description: "Quy tắc nâng cao cho quy trình có điều kiện phân nhánh, nhiều người thực hiện, hoặc cần phê duyệt"
---

## Quy Tắc SOP Nâng Cao

### Khi quy trình có phân nhánh
```
Điều kiện [A] → Thực hiện bước X
Điều kiện [B] → Thực hiện bước Y
Điều kiện [C] → Báo quản lý
```

### Khi có nhiều người tham gia
- Ghi rõ **SWIM LANE**: NV Ca / Quản lý / Khách
- Xác định điểm bàn giao giữa các role
- Tài liệu bàn giao (phiếu, ghi chú)

### Khi cần phê duyệt
- Ai phê duyệt (chức danh, không phải tên)
- Thẩm quyền phê duyệt tối đa
- Thời gian phê duyệt tối đa
- Fallback khi không liên hệ được

### Ví dụ quy trình phức tạp
- Xử lý đồ bị hư cần bồi thường (NV → Quản lý → Khách)
- Nhận đơn giao nhận tận nơi (Khách → App/Điện thoại → NV → Shipper)
- Bảo dưỡng máy định kỳ (NV báo → Quản lý duyệt → Kỹ thuật → NV confirm)
