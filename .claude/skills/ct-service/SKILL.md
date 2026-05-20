---
name: ct-service
description: Tạo mô tả dịch vụ mới cho Tiệm Giặt Sấy 24h — tên dịch vụ, quy trình, giá cả, thời gian, và điều kiện áp dụng. Dùng khi ra mắt dịch vụ mới hoặc chuẩn hóa dịch vụ hiện có.
model: sonnet
effort: low
---

# Tạo Mô Tả Dịch Vụ Mới

## Template dịch vụ

```
TÊN DỊCH VỤ: [Tên]
MÃ DV: [DV001...]

MÔ TẢ:
[Dịch vụ làm gì, phù hợp với khách nào]

BẢNG GIÁ:
- Dưới 3kg: ____đ
- 3–5kg: ____đ  
- Trên 5kg: ____đ/kg

THỜI GIAN:
- Thông thường: ____ tiếng
- Cấp tốc (phụ thu ____%): ____ tiếng

QUY TRÌNH:
1. 
2. 
3. 

ĐIỀU KIỆN:
- Áp dụng cho loại đồ nào
- Không áp dụng cho loại đồ nào

GHI CHÚ NHÂN VIÊN:
[Lưu ý khi thực hiện dịch vụ này]
```

## Dịch vụ tiêu chuẩn tiệm giặt 24h

| Dịch vụ | Mô tả | Đặc điểm |
|---------|-------|----------|
| Giặt thường | Giặt máy thông thường | Kinh tế, phổ biến |
| Giặt nhanh | Chu kỳ ngắn, ưu tiên | Phụ thu |
| Giặt + Sấy | Giặt và sấy khô hoàn toàn | Tiện lợi |
| Giặt hấp | Giặt + là phẳng hơi nước | Cho đồ công sở |
| Giặt đồ dày | Chăn, mền, gối | Tính riêng |
| Giặt đặc biệt | Len, lụa, đồ hiệu | Tính theo món |

## Ví dụ

**Input**: Tạo dịch vụ "Giặt + Sấy + Gấp" cao cấp cho khách bận rộn.

**Output**:

```
TÊN DỊCH VỤ: Giặt Sấy Gấp Trọn Gói
MÃ DV: DV005

MÔ TẢ:
Giặt sạch + sấy khô + gấp phẳng gọn gàng — khách về nhà cất đồ được ngay.
Phù hợp với dân văn phòng, gia đình bận rộn không có thời gian gấp đồ.

BẢNG GIÁ:
- Dưới 3kg: 90.000đ
- 3–5kg: 120.000đ
- Trên 5kg: 28.000đ/kg

THỜI GIAN:
- Thông thường: 5–6 tiếng
- Cấp tốc (+30%): 3–4 tiếng

QUY TRÌNH:
1. Nhận đồ, cân, ghi phiếu (đánh dấu "Gói Trọn Gói")
2. Phân loại + giặt theo chất liệu
3. Sấy đến khô hoàn toàn
4. Gấp phẳng từng món, xếp ngăn nắp theo loại (áo riêng, quần riêng)
5. Đóng gói vào túi trong suốt, dán nhãn mã đơn bên ngoài

ĐIỀU KIỆN:
- Áp dụng cho đồ cotton, đồ thường
- Không áp dụng cho đồ len/lụa/đặc biệt (dùng dịch vụ đặc biệt)

GHI CHÚ NHÂN VIÊN:
Gấp đồ đúng cách: áo gấp phẳng tay hoặc lướt bàn là nhẹ; quần gấp theo đường chỉ giữa.
```
