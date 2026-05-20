---
name: ct-figma-storyboard
description: Vẽ sơ đồ quy trình vận hành Tiệm Giặt Sấy 24h dạng flowchart — quy trình nhận đồ, xử lý sự cố, bàn giao ca, chăm sóc khách hàng. Dùng khi cần document hóa quy trình để đào tạo.
model: sonnet
effort: medium
---

# Sơ Đồ Quy Trình Vận Hành

## Input

```
QUY TRÌNH CẦN VẼ: [Nhận đồ / Xử lý sự cố / Bàn giao ca / Giao đồ / Khác]
MỨC ĐỘ CHI TIẾT: [Tổng quan / Chi tiết từng bước / Có điểm quyết định]
```

## Quy trình nhận đồ

```
Khách vào tiệm
    ↓
Hỏi dịch vụ cần
    ↓
Cân + đếm đồ
    ↓
Ghi phiếu nhận
    ↓
Tình trạng đặc biệt? → CÓ → Chụp ảnh + ghi chú
    ↓ KHÔNG
Gắn tag mã đơn
    ↓
Xác nhận giờ hẹn trả + giá
    ↓
Thu cọc (nếu có)
    ↓
HOÀN THÀNH NHẬN ĐỒ
```

## Quy trình xử lý sự cố

```
Phát hiện sự cố
    ↓
Ảnh hưởng đồ khách? → CÓ → Lấy đồ ra + chụp ảnh + báo quản lý
    ↓ KHÔNG
Ảnh hưởng hoạt động? → CÓ → Chuyển dự phòng + ghi nhận
    ↓ KHÔNG
Ghi vào sổ sự cố + xử lý trong ca
```

## Quy trình bàn giao ca

```
Kiểm tra máy móc (chạy/hỏng/bảo trì)
    ↓
Đếm đơn đang chạy + đơn chờ
    ↓
Kiểm tra nguyên liệu (bột, xả, túi)
    ↓
Bàn giao tiền mặt + phiếu đơn
    ↓
Ký sổ bàn giao
    ↓
CA MỚI BẮT ĐẦU
```

## Quy trình giao đồ cho khách

```
Khách đến lấy
    ↓
Tìm đơn theo mã/SĐT
    ↓
Tìm thấy? → KHÔNG → Tra cứu + báo quản lý
    ↓ CÓ
Kiểm tra trước mặt khách
    ↓
Đủ đồ + OK? → KHÔNG → Xử lý khiếu nại
    ↓ CÓ
Thu tiền còn lại
    ↓
Ghi hoàn thành đơn
```

## Ví dụ

**Yêu cầu**: Vẽ quy trình xử lý đơn giặt hấp (sơ mi, vest công sở).

**Output**:

```
Nhận đơn giặt hấp
    ↓
Kiểm tra chất liệu (cotton / pha / tổng hợp)
    ↓
Giặt máy nhẹ 30°C, chu kỳ nhẹ
    ↓
Vắt nhẹ (không vắt mạnh — tránh nhàu)
    ↓
Phơi hoặc sấy nhiệt thấp 15 phút (bán khô)
    ↓
Hấp phẳng bằng bàn là hơi
    ↓
Còn nhàu/vết? → CÓ → Hấp lại khu vực đó
    ↓ KHÔNG
Treo đứng hoặc gấp phẳng + đóng túi trong suốt
    ↓
Dán nhãn mã đơn bên ngoài
    ↓
HOÀN THÀNH — chờ khách lấy
```

Thời gian chuẩn: 2–3 tiếng cho đơn 5–7 món.
