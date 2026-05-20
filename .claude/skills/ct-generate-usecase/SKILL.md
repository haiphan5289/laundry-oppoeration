---
name: ct-generate-usecase
description: Tạo quy trình nghiệp vụ mới cho Tiệm Giặt Sấy 24h — từ mô tả tình huống đến SOP hoàn chỉnh gồm các bước, người thực hiện, thời gian, và điều kiện ngoại lệ.
model: sonnet
effort: medium
---

# Tạo Quy Trình Nghiệp Vụ Mới

## Input

```
QUY TRÌNH: [Tên quy trình]
MÔ TẢ: [Cần xử lý tình huống gì]
NGƯỜI THỰC HIỆN: [Nhân viên / Quản lý / Khách tự phục vụ]
```

## Output — SOP (Standard Operating Procedure)

### [Tên quy trình]

**Mục đích**: ...
**Người thực hiện**: ...
**Thời gian thực hiện**: ...
**Điều kiện áp dụng**: ...

#### Các bước

| Bước | Hành động | Người làm | Thời gian | Ghi chú |
|------|-----------|-----------|-----------|---------|
| 1 | | | | |
| 2 | | | | |

#### Xử lý ngoại lệ

| Tình huống | Hành động |
|-----------|-----------|
| | |

#### Tài liệu liên quan
- Phiếu/biểu mẫu cần dùng
- Người cần báo cáo

## Ví dụ quy trình thường tạo

- Nhận đồ khách vắng mặt (gửi qua shipper)
- Xử lý đồ không có người lấy sau 7 ngày
- Nhận đơn đặt trước qua điện thoại
- Kiểm tra và bảo dưỡng máy định kỳ
- Kết ca và bàn giao

## Ví dụ SOP đã tạo

**Input**:
```
QUY TRÌNH: Xử lý đồ khách không lấy sau 7 ngày
MÔ TẢ: Đơn hàng đã xong nhưng khách không đến lấy, cần quy trình xử lý lưu kho
NGƯỜI THỰC HIỆN: Nhân viên ca + Quản lý
```

**Output**:

### Xử Lý Đồ Khách Không Lấy Sau 7 Ngày

**Mục đích**: Bảo quản đồ và tránh thất lạc khi khách trễ hẹn
**Người thực hiện**: Nhân viên ca + Quản lý (nếu quá 7 ngày)
**Thời gian thực hiện**: 5 phút/đơn
**Điều kiện áp dụng**: Đơn đã hoàn thành nhưng chưa giao sau 3 ngày

| Bước | Hành động | Người làm | Thời gian |
|------|-----------|-----------|-----------|
| 1 | Gọi điện nhắc khách | Nhân viên ca | Ngày thứ 3 |
| 2 | Chụp ảnh + ghi sổ lưu kho | Nhân viên ca | Ngày thứ 4 nếu chưa lấy |
| 3 | Gửi tin nhắn nhắc lần 2 | Nhân viên ca | Ngày thứ 5 |
| 4 | Báo quản lý | Nhân viên ca | Ngày thứ 7 |
| 5 | Quản lý liên hệ và quyết định | Quản lý | Ngày thứ 7–10 |
