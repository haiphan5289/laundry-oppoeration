---
name: ct-cell
description: Tạo mẫu phiếu vận hành cho Tiệm Giặt Sấy 24h — phiếu nhận đồ, phiếu giao đồ, phiếu kiểm tra ca, phiếu sự cố. Dùng khi cần chuẩn hóa biểu mẫu ghi nhận thông tin.
model: sonnet
effort: low
---

# Tạo Mẫu Phiếu Vận Hành

## Input

```
LOẠI PHIẾU: [Nhận đồ / Giao đồ / Kiểm tra ca / Sự cố]
THÔNG TIN CẦN GHI: [Tên khách, SĐT, mã đơn, dịch vụ, giá, giờ hẹn...]
```

## Loại phiếu

### Phiếu Nhận Đồ
```
TIỆM GIẶT SẤY 24H
─────────────────────────────
Mã đơn: #_______ Ngày: ___/___/___
Giờ nhận: _______ Ca: Sáng/Chiều/Tối/Đêm

THÔNG TIN KHÁCH HÀNG
Tên: _________________________
SĐT: _________________________

DANH SÁCH ĐỒ
STT | Mô tả | Số lượng | Ghi chú
 1  |       |          |
 2  |       |          |
 3  |       |          |

DỊCH VỤ
☐ Giặt thường  ☐ Giặt nhanh  ☐ Giặt hấp  ☐ Giặt khô

Tổng tiền: __________ đ
Đặt cọc:  __________ đ
Hẹn trả:  ___/___/___ lúc _______

Nhân viên nhận: _______________
Chữ ký khách: ________________
─────────────────────────────
Lưu ý tình trạng đồ khi nhận:
______________________________
```

### Phiếu Giao Đồ
```
PHIẾU GIAO ĐỒ - Mã đơn: #_______
Ngày giao: ___/___/___ Giờ: _______
Nhân viên giao: ________________
Khách nhận (ký): _______________
Còn lại: __________ đ
Tình trạng: ☐ Đầy đủ  ☐ Thiếu ___________
```

### Phiếu Kiểm Tra Ca
```
KIỂM TRA ĐẦU CA - Ngày: ___/___/___
Ca: _________ NV: _________________

THIẾT BỊ
Máy giặt: 1☐ 2☐ 3☐ 4☐ (✓OK / ✗Hỏng)
Máy sấy:  1☐ 2☐ 3☐    (✓OK / ✗Hỏng)

NGUYÊN LIỆU
Bột giặt: ☐Đủ ☐Sắp hết ☐Hết
Nước xả:  ☐Đủ ☐Sắp hết ☐Hết
Túi đựng: ☐Đủ ☐Sắp hết ☐Hết

BÀN GIAO
Đơn đang chạy: ___ Đơn chờ: ___
Ghi chú: ____________________________
```

## Ví dụ phiếu đã điền thực tế

```
TIỆM GIẶT SẤY 24H
─────────────────────────────
Mã đơn: #0452  Ngày: 22/04/2026
Giờ nhận: 08:30  Ca: Sáng

THÔNG TIN KHÁCH HÀNG
Tên: Anh Tuấn
SĐT: 0901 234 567

DANH SÁCH ĐỒ
STT | Mô tả           | Số lượng | Ghi chú
 1  | Áo sơ mi trắng  | 3        | 1 cái ố vàng cổ
 2  | Quần âu         | 2        |
 3  | Áo thun         | 4        |

Tổng kg: 3.2 kg
DỊCH VỤ: ☑ Giặt thường

Tổng tiền: 64.000 đ
Đặt cọc:  30.000 đ
Hẹn trả:  22/04/2026 lúc 14:00

Nhân viên nhận: Lan
─────────────────────────────
Lưu ý: Áo sơ mi #1 có vết ố cổ áo — đã chụp ảnh
```
