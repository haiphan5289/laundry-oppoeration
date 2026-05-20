---
name: ct-alternative-approaches
description: Đề xuất 3–5 phương án xử lý tình huống vận hành Tiệm Giặt Sấy 24h. Dùng khi cần so sánh các cách giải quyết sự cố, cải tiến quy trình, hoặc đưa ra quyết định vận hành.
model: sonnet
effort: medium
---

# Đề Xuất Phương Án Xử Lý

## Sử dụng

Mô tả tình huống, mình sẽ đề xuất 3–5 phương án với ưu/nhược điểm và khuyến nghị.

## Input

```
TÌNH HUỐNG: [Mô tả sự cố hoặc vấn đề cần giải quyết]
CA: [Sáng/Chiều/Tối/Đêm]
ƯU TIÊN: [Cao/Trung bình/Thấp]
```

## Format output

### Phương án 1: [Tên ngắn gọn]
- **Mô tả**: Làm gì cụ thể
- **Ưu điểm**: Nhanh / rẻ / ít rủi ro...
- **Nhược điểm**: Hạn chế gì
- **Khi nào dùng**: Điều kiện phù hợp

### So sánh

| Tiêu chí | PA1 | PA2 | PA3 |
|----------|-----|-----|-----|
| Tốc độ xử lý | ⚡⚡⚡ | ⚡⚡ | ⚡ |
| Chi phí | 💰 | 💰💰 | 💰💰💰 |
| Rủi ro | 🟢 | 🟡 | 🔴 |
| Khách hàng hài lòng | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |

### Khuyến nghị
Phương án X phù hợp nhất vì...

## Ví dụ tình huống

- Máy sấy hỏng 1 cái, còn 20 đơn cần sấy
- Khách yêu cầu bồi thường đồ bị hư
- Ca tối thiếu 1 nhân viên
- Hóa chất tẩy vết hết hàng lúc 2h sáng

## Ví dụ đầy đủ

**Tình huống**: Ca tối thiếu 1 nhân viên, hiện còn 1 người, đang có 18 đơn tồn cần xử lý trước 6h sáng.

### Phương án 1: Ưu tiên đơn theo deadline khách hẹn
- **Mô tả**: Sắp xếp đơn theo giờ khách hẹn lấy, xử lý đơn gần hạn nhất trước
- **Ưu điểm**: Không trễ hẹn với khách đặt lịch cụ thể
- **Nhược điểm**: Đơn không có giờ hẹn rõ có thể bị đẩy sang sáng
- **Khi nào dùng**: Có nhiều khách đặt giờ lấy cụ thể trong đêm

### Phương án 2: Gom mẻ tối đa công suất máy
- **Mô tả**: Chạy 4 máy giặt song song, gom đơn cùng loại vải để giảm số mẻ
- **Ưu điểm**: Xử lý tổng khối lượng đồ nhanh nhất có thể
- **Nhược điểm**: Cần phân loại kỹ trước — 1 mình dễ nhầm đơn nếu quá nhiều mẻ
- **Khi nào dùng**: Phần lớn đơn cùng loại đồ, ít hẹn giờ cụ thể

### Phương án 3: Gọi nhân viên tăng ca
- **Mô tả**: Báo quản lý gọi thêm người hỗ trợ ca đêm (tăng ca hoặc gọi NV dự phòng)
- **Ưu điểm**: Giải quyết toàn bộ 18 đơn đúng giờ, chất lượng đảm bảo
- **Nhược điểm**: Phát sinh chi phí tăng ca, cần quản lý duyệt
- **Khi nào dùng**: Tải > 15 đơn mà 1 nhân viên không đảm bảo chất lượng và on-time

### So sánh

| Tiêu chí | PA1 | PA2 | PA3 |
|----------|-----|-----|-----|
| Tốc độ xử lý | ⚡⚡ | ⚡⚡⚡ | ⚡⚡⚡ |
| Chi phí | 💰 | 💰 | 💰💰 |
| Rủi ro bỏ sót đơn | 🟡 | 🟡 | 🟢 |
| Đảm bảo on-time | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ |

### Khuyến nghị
Kết hợp PA1 + PA2: gom mẻ tối đa nhưng ưu tiên theo deadline. Nếu 18 đơn có > 10 đơn cần giao trước 8h, chuyển sang PA3 — báo quản lý gọi thêm người.
