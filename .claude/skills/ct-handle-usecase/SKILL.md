---
name: ct-handle-usecase
description: Thêm bước xử lý mới vào một quy trình vận hành đã có của Tiệm Giặt Sấy 24h. Dùng khi quy trình hiện tại thiếu bước, cần bổ sung tình huống ngoại lệ, hoặc cập nhật theo thực tế vận hành.
model: sonnet
effort: low
---

# Bổ Sung Bước Vào Quy Trình Hiện Có

## Khi nào dùng
- Quy trình chuẩn không cover được tình huống mới gặp phải
- Cần thêm bước kiểm soát chất lượng vào giữa quy trình
- Phát sinh tình huống ngoại lệ chưa có hướng xử lý

## Input

```
QUY TRÌNH HIỆN TẠI: [Tên quy trình cần bổ sung]
THÊM VÀO SAU BƯỚC: [Số bước hoặc tên bước]
TÌNH HUỐNG MỚI: [Mô tả tình huống chưa được cover]
```

## Format

```
QUY TRÌNH HIỆN TẠI: [Tên quy trình]
THÊM VÀO SAU BƯỚC: [Số bước]
TÌNH HUỐNG MỚI: [Mô tả]
```

## Output

Mô tả bước mới với:
- **Hành động**: Làm gì cụ thể
- **Ai làm**: Nhân viên ca / Quản lý
- **Khi nào**: Điều kiện trigger
- **Thời gian**: Bao lâu
- **Tài liệu**: Phiếu/ghi chú cần cập nhật

## Ví dụ

**Tình huống**: Khách để quên đồ không lấy sau 3 ngày
**Bổ sung vào**: Quy trình giao đồ, sau bước "Đơn chờ quá 3 ngày"

→ **Bước mới**: Gọi điện nhắc khách → Chờ 24h → Chụp ảnh đồ + ghi sổ lưu kho → Báo quản lý nếu quá 7 ngày
