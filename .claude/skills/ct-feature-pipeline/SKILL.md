---
name: ct-feature-pipeline
description: Pipeline xử lý đơn hàng end-to-end cho Tiệm Giặt Sấy 24h — từ nhận đồ → phân loại → giặt → sấy → gấp → giao. Dùng khi cần chuẩn hóa quy trình hoặc đào tạo nhân viên mới.
model: sonnet
effort: medium
---

# Pipeline Xử Lý Đơn Hàng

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
