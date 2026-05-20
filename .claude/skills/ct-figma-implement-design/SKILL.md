---
name: ct-figma-implement-design
description: Thiết kế layout vận hành cho Tiệm Giặt Sấy 24h — bảng giá treo tiệm, sơ đồ bố trí máy móc, biển hiệu quy định, banner khuyến mãi. Dùng khi cần chuẩn hóa hình ảnh tiệm.
model: sonnet
effort: medium
---

# Thiết Kế Layout Vận Hành Tiệm

## Input

```
LOẠI THIẾT KẾ: [Bảng giá / Sơ đồ bố trí / Biển hiệu / Banner khuyến mãi]
THÔNG TIN HIỂN THỊ: [Nội dung cần có trên thiết kế]
KÍCH THƯỚC: [A0 / A1 / A3 / Khác]
```

## Loại thiết kế

### Bảng giá treo tiệm
- Kích thước: A1 hoặc A0
- Thông tin: Dịch vụ | Đơn giá | Thời gian | Ghi chú
- Yêu cầu: Chữ đủ to để đọc từ 2m, nền sáng, chữ tối

### Sơ đồ bố trí tiệm
- Vị trí máy giặt, máy sấy
- Khu vực nhận/giao đồ
- Khu vực chờ khách
- Lối thoát hiểm

### Biển hiệu quy định
- Quy trình nhận đồ cho khách tự phục vụ
- Chính sách giá / bồi thường
- Giờ mở cửa / liên hệ

### Banner khuyến mãi
- Combo giặt + sấy
- Thẻ khách hàng thân thiết
- Giảm giá giờ vắng

## Nguyên tắc thiết kế tiệm giặt

- **Màu sắc**: Xanh dương / trắng gợi sạch sẽ, tươi mát
- **Font chữ**: Rõ ràng, không serif, cỡ chữ lớn
- **Hình ảnh**: Máy giặt hiện đại, đồ sạch thơm
- **Thông tin liên hệ**: Luôn có SĐT nổi bật

## Ví dụ

**Yêu cầu**: Tạo bảng giá treo tiệm khổ A1.

**Layout đề xuất**:
```
┌──────────────────────────────────────────┐
│     TIỆM GIẶT SẤY 24H  ☎ 0901 234 567  │  ← Header xanh dương
├──────────────────────────────────────────┤
│  DỊCH VỤ          ĐƠN GIÁ    THỜI GIAN │
│  Giặt thường      25.000đ/kg  3–4 tiếng │
│  Giặt + Sấy       35.000đ/kg  4–5 tiếng │
│  Giặt nhanh       +30%        1.5–2 tiếng│
│  Chăn đơn         80.000đ     4–5 tiếng │
│  Chăn đôi        120.000đ     5–6 tiếng │
│  Giặt sơ mi/vest  30.000đ/cái 2–3 tiếng │
├──────────────────────────────────────────┤
│  ✓ Nhận 24/7   ✓ Giao nhận tận nơi     │  ← Footer trắng
└──────────────────────────────────────────┘
```
- Chữ dịch vụ: font 36pt, đậm
- Số giá: font 40pt, màu cam nổi bật
- In trên nền trắng, viền xanh dương
