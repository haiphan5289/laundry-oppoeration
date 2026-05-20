---
name: ct-target
description: Đặt và theo dõi KPI/mục tiêu vận hành Tiệm Giặt Sấy 24h — doanh thu ca, số đơn, chất lượng dịch vụ, hiệu suất máy. Dùng cuối ca hoặc đầu tháng để lập/review kế hoạch.
model: sonnet
effort: low
---

# KPI & Mục Tiêu Vận Hành

## KPI theo dõi hàng ca

| Chỉ số | Công thức | Mục tiêu |
|--------|-----------|---------|
| Số đơn hoàn thành | Đơn xong / Đơn nhận | ≥ 95% |
| On-time rate | Đơn đúng giờ / Tổng đơn | ≥ 90% |
| Tỷ lệ khiếu nại | Khiếu nại / Tổng đơn | ≤ 2% |
| Hiệu suất máy | Giờ chạy / Giờ ca | ≥ 70% |

## Báo cáo ca

```
BÁO CÁO CA [Sáng/Chiều/Tối/Đêm]
Ngày: ___/___/___  NV: ____________

SỐ LIỆU
Đơn nhận: ___ Đơn hoàn thành: ___ Đơn delay: ___
Doanh thu: _________ đ
Khiếu nại: ___

THIẾT BỊ
Máy hoạt động: ___/4 giặt + ___/3 sấy
Sự cố trong ca: ☐ Không ☐ Có → ___________

NGUYÊN LIỆU
Bột giặt đã dùng: ___ kg  Còn lại: ___ kg
Nước xả đã dùng: ___ lít  Còn lại: ___ lít

BÀNG GIAO CHO CA SAU
Đơn đang chạy: ___ Đơn chờ: ___
Lưu ý: _______________________________
```

## Mục tiêu tháng

- Doanh thu: _________ đ/tháng
- Số đơn: _________ đơn/tháng
- Đánh giá 5 sao: ≥ ___% đơn
- Zero sự cố máy: _____ ngày liên tục

## Ví dụ

**Báo cáo ca chiều 22/04/2026 — NV: Lan**

```
BÁO CÁO CA Chiều
Ngày: 22/04/2026  NV: Lan

SỐ LIỆU
Đơn nhận: 14  Đơn hoàn thành: 13  Đơn delay: 1
(Đơn #0455 trễ 45 phút do xếp lịch máy — đã báo khách trước 30 phút)
Doanh thu: 1.420.000 đ
Khiếu nại: 0

THIẾT BỊ
Máy hoạt động: 4/4 giặt + 3/3 sấy
Sự cố trong ca: ☑ Có → Máy giặt số 2 rung nhẹ bất thường — ghi sổ bảo dưỡng

NGUYÊN LIỆU
Bột giặt đã dùng: 1.2 kg  Còn lại: 3.8 kg
Nước xả đã dùng: 0.8 lít  Còn lại: 2.4 lít

BÀNG GIAO CHO CA TỐI
Đơn đang chạy: 2  Đơn chờ: 1
Lưu ý: Theo dõi máy số 2 — rung bất thường; đơn #0456 khách hẹn lấy 22h
```

**Đánh giá KPI ca**: On-time 92.8% (13/14 đơn đúng giờ) ✅ đạt mục tiêu ≥ 90%.
