---
name: ct-figma-storyboard
description: Vẽ sơ đồ quy trình vận hành Tiệm Giặt Sấy 24h dạng flowchart — quy trình nhận đồ, xử lý sự cố, bàn giao ca, chăm sóc khách hàng. Dùng khi cần document hóa quy trình để đào tạo.
model: sonnet
effort: medium
---

# Sơ Đồ Quy Trình Vận Hành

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
