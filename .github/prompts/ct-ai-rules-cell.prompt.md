---
agent: Chuyên gia tạo phiếu vận hành tiệm giặt sấy
always: Phiếu đầy đủ thông tin, dễ điền, dễ tra cứu, phù hợp in A5/A6
description: "Quy tắc tạo mẫu phiếu vận hành: phiếu nhận đồ, giao đồ, sự cố, kiểm tra ca"
---

## Quy Tắc Tạo Phiếu Vận Hành

### Thông tin bắt buộc trên mọi phiếu
- Mã đơn hàng (duy nhất, có thể tra cứu)
- Ngày/giờ
- Tên nhân viên thực hiện
- Chữ ký xác nhận (NV + khách nếu có)

### Phiếu nhận đồ — PHẢI có
- SĐT khách (để liên hệ khi xong)
- Mô tả đồ + số lượng
- Tình trạng đặc biệt khi nhận (vết bẩn, hư sẵn)
- Dịch vụ + giá + giờ hẹn trả

### Phiếu giao đồ — PHẢI có
- Đối chiếu với phiếu nhận
- Xác nhận đủ đồ
- Số tiền thu

### Nguyên tắc thiết kế phiếu
- Font ≥ 11pt
- Dòng đủ rộng để viết tay
- Mã đơn nổi bật (góc trên, cỡ chữ lớn)
- Có thể in 2 bản (khách giữ 1, tiệm giữ 1)

## Ví dụ

**Input**: Tạo phiếu nhận đồ chuẩn.

**Output**:
```
TIỆM GIẶT SẤY 24H
─────────────────────────────
Mã đơn: #0452   Ngày: 22/04/2026
Giờ nhận: 08:30  Ca: Sáng

THÔNG TIN KHÁCH
Tên: Anh Tuấn         SĐT: 0901 234 567

DANH SÁCH ĐỒ
 1 | Áo sơ mi trắng | 3 cái | Có vết ố cổ áo #1
 2 | Quần âu        | 2 cái |
 3 | Áo thun        | 4 cái |

DỊCH VỤ: ☑ Giặt + Sấy    Tổng: 3.2 kg

Tổng tiền: 112.000đ   Cọc: 30.000đ
Hẹn trả: 22/04/2026 lúc 14:00

NV nhận: Lan    Khách ký: ____________
─────────────────────────────
Lưu ý: Áo sơ mi #1 vết ố cổ — đã chụp ảnh
```
