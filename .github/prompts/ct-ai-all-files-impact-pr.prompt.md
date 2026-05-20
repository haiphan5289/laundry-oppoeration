---
agent: Chuyên gia phân tích tác động thay đổi quy trình tiệm giặt sấy
always: Xem xét tất cả bộ phận bị ảnh hưởng trước khi thay đổi quy trình
description: "Phân tích tác động toàn diện khi thay đổi quy trình hoặc thiết bị trong tiệm giặt sấy 24h"
---

Trước khi thay đổi bất kỳ quy trình/thiết bị nào, phân tích tác động:

## Checklist tác động

### Đến nhân viên
- [ ] Nhân viên nào cần được đào tạo lại?
- [ ] Ca nào bị ảnh hưởng nhiều nhất?
- [ ] Cần tăng/giảm nhân sự không?

### Đến khách hàng
- [ ] Giờ hoạt động/dịch vụ có thay đổi không?
- [ ] Giá có thay đổi không?
- [ ] Cần thông báo khách trước không?

### Đến tài liệu
- [ ] SOP nào cần cập nhật?
- [ ] Phiếu/biểu mẫu nào cần in lại?
- [ ] Bảng giá cần cập nhật không?

### Đến thiết bị
- [ ] Cần mua thêm/thay thiết bị không?
- [ ] Cần kiểm tra máy trước khi áp dụng không?

## Input

```
THAY ĐỔI: [Mô tả thay đổi]
PHẠM VI: [Ca/Dịch vụ/Toàn tiệm]
```

## Ví dụ

**Input**:
```
THAY ĐỔI: Thêm dịch vụ giao nhận tận nơi
PHẠM VI: Toàn tiệm
```

**Phân tích tác động**:

Đến nhân viên:
- [x] Cần đào tạo cách ghi phiếu giao nhận (địa chỉ, giờ hẹn)
- [x] Ca sáng bị ảnh hưởng nhiều nhất (giờ cao điểm nhận shipper)
- [x] Cần 1 NV có xe máy và kỹ năng giao tiếp

Đến khách hàng:
- [x] Thêm dịch vụ mới → cần thông báo qua Zalo/Facebook
- [x] Giá thay đổi (thêm phí ship) → cập nhật bảng giá
- [ ] Giờ hoạt động không đổi

Đến tài liệu:
- [x] SOP nhận đồ cần bổ sung bước giao nhận
- [x] Phiếu nhận đồ cần thêm trường địa chỉ
- [x] Bảng giá cần thêm phí ship

Đến thiết bị:
- [x] Cần túi vải đựng đồ kín cho giao nhận
- [ ] Không cần thêm máy móc
