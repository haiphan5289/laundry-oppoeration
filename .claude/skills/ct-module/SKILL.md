---
name: ct-module
description: Tạo module vận hành mới cho Tiệm Giặt Sấy 24h — một mảng nghiệp vụ mới như dịch vụ mới, khu vực mới, hoặc kênh tiếp nhận đơn mới. Output gồm SOP, phiếu, phân công, và KPI.
model: sonnet
effort: high
---

# Tạo Module Vận Hành Mới

## Input

```
MODULE: [Tên mảng nghiệp vụ mới]
MÔ TẢ: [Cần vận hành gì]
QUY MÔ: [Nhỏ / Vừa / Lớn]
```

## Output — Bộ tài liệu module đầy đủ

### 1. Mô tả dịch vụ/nghiệp vụ
- Dịch vụ là gì, phục vụ ai
- Điểm khác biệt so với dịch vụ hiện có

### 2. Quy trình vận hành (SOP)
- Các bước từ đầu đến cuối
- Người thực hiện từng bước
- Thời gian chuẩn

### 3. Biểu mẫu cần có
- Phiếu nhận / giao
- Checklist kiểm tra
- Báo cáo ca

### 4. Phân công nhân sự
- Cần bao nhiêu người/ca
- Kỹ năng yêu cầu
- Training cần thiết

### 5. Thiết bị & nguyên liệu
- Cần thêm thiết bị gì
- Nguyên liệu bổ sung

### 6. KPI đo lường
- Chỉ số nào cần theo dõi
- Mục tiêu tháng đầu

## Ví dụ module

- **Dịch vụ giao nhận tận nơi**: nhận + giao đồ tại nhà khách
- **Giặt đồ doanh nghiệp**: ký hợp đồng với khách sạn/nhà hàng
- **Tủ đồ tự phục vụ 24h**: khách tự bỏ đồ, tự lấy theo mã

## Ví dụ module đã tạo đầy đủ

**Input**:
```
MODULE: Dịch vụ giao nhận tận nơi
MÔ TẢ: Nhân viên đến nhà khách nhận đồ và giao lại sau khi giặt xong
QUY MÔ: Nhỏ (thử nghiệm bán kính 3km)
```

**Output tóm tắt**:

1. **Mô tả**: Khách đặt lịch qua điện thoại → nhân viên đến nhà nhận → giặt tại tiệm → giao về nhà.
2. **SOP**: Nhận lịch → xác nhận địa chỉ → đi nhận (30 phút) → giặt bình thường → giao về (30 phút) → thu tiền
3. **Biểu mẫu**: Phiếu nhận đồ tại nhà (bổ sung thêm ô địa chỉ, giờ hẹn giao)
4. **Phân công**: 1 nhân viên có xe máy, kỹ năng giao tiếp tốt
5. **Thiết bị**: Túi vải đựng đồ kín, xe máy, điện thoại nhận lịch
6. **KPI tháng 1**: ≥ 20 đơn giao nhận, on-time ≥ 90%, không mất đồ
