---
name: ct-feature-pipeline
description: Pipeline xử lý đơn hàng end-to-end cho Tiệm Giặt Sấy 24h — từ nhận đồ → phân loại → giặt → sấy → gấp → giao. Dùng khi cần chuẩn hóa quy trình hoặc đào tạo nhân viên mới.
model: sonnet
effort: medium
---

# Pipeline Xử Lý Đơn Hàng

## Input

```
TÌNH HUỐNG: [Đơn hàng mới / Đơn bị kẹt ở bước nào / Cần đào tạo bước nào]
MÃ ĐƠN: [Nếu có]
DỊCH VỤ: [Giặt thường / Giặt + Sấy / Giặt hấp / ...]
```

## Tổng quan

```
NHẬN ĐỒ → PHÂN LOẠI → GIẶT → SẤY/PHƠI → GẤP/HẤP → ĐÓNG GÓI → GIAO
```

## Chi tiết từng bước

### 1. Nhận đồ (5–10 phút)
- [ ] Cân + đếm số lượng
- [ ] Ghi phiếu nhận đồ (tên, SĐT, dịch vụ, giá, giờ hẹn trả)
- [ ] Chụp ảnh đồ có dấu hiệu hư sẵn
- [ ] Gắn tag mã đơn vào túi
- [ ] Thu cọc (nếu có)

### 2. Phân loại (3–5 phút)
- [ ] Tách màu tối / màu sáng / trắng
- [ ] Tách vải thường / vải đặc biệt (len, lụa, đồ trẻ em)
- [ ] Kiểm tra túi/ví còn sót trong đồ không

### 3. Giặt
- [ ] Chọn chương trình phù hợp loại vải
- [ ] Đổ đúng lượng bột giặt / nước xả
- [ ] Không nhồi quá 80% công suất máy
- [ ] Gắn tag mã đơn lên máy

### 4. Sấy / Phơi
- [ ] Kiểm tra nhãn đồ trước khi sấy
- [ ] Chỉnh nhiệt độ phù hợp
- [ ] Không để đồ trong máy sấy sau khi xong

### 5. Gấp / Hấp
- [ ] Gấp gọn, phân loại theo từng đơn
- [ ] Hấp phẳng nếu dịch vụ có yêu cầu

### 6. Đóng gói
- [ ] Cho vào túi nilon sạch
- [ ] Dán nhãn mã đơn bên ngoài

### 7. Giao đồ
- [ ] Đối chiếu phiếu gốc
- [ ] Kiểm tra đầy đủ trước mặt khách
- [ ] Thu tiền còn lại
- [ ] Ghi sổ hoàn thành

## Thời gian chuẩn

| Dịch vụ | Thời gian |
|---------|-----------|
| Giặt thường | 3–4 tiếng |
| Giặt nhanh | 1.5–2 tiếng |
| Giặt + sấy | 4–5 tiếng |
| Giặt hấp | 2–3 tiếng |

## Ví dụ

**Đơn #0452** — Anh Tuấn, nhận 08:30, dịch vụ Giặt + Sấy, 3.2kg áo sơ mi + quần âu + áo thun.

| Bước | Thời điểm | Ghi chú |
|------|-----------|---------|
| Nhận đồ | 08:30 | Cân 3.2kg, ghi phiếu, chụp ảnh vết ố cổ áo |
| Phân loại | 08:35 | Tách áo trắng (3) riêng, đồ màu (6) riêng |
| Giặt (mẻ trắng) | 08:40 | Máy 2, chương trình cotton 40°C, bột giặt 50g |
| Giặt (mẻ màu) | 08:45 | Máy 3, chương trình màu 30°C |
| Sấy | 11:30 | Máy sấy 1, nhiệt trung bình 50 phút |
| Gấp + Đóng gói | 12:30 | Phân theo đơn, dán nhãn #0452 |
| Giao khách | 14:00 | Khách đến đúng giờ, thu 34.000đ còn lại |

**Tổng thời gian**: 5.5 tiếng — đúng cam kết.
