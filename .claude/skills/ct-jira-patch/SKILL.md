---
name: ct-jira-patch
description: Ghi nhận và theo dõi vấn đề vận hành Tiệm Giặt Sấy 24h — tạo ticket sự cố, theo dõi tiến độ xử lý, cập nhật trạng thái. Dùng khi cần document hóa sự cố để theo dõi và báo cáo.
model: sonnet
effort: low
---

# Ghi Nhận & Theo Dõi Vấn Đề Vận Hành

## Input

```
TÌNH HUỐNG: [Mô tả sự cố cần ghi nhận]
CA: [Sáng / Chiều / Tối / Đêm]
NHÂN VIÊN BÁO: [Tên NV]
ĐỘ KHẨN: [Khẩn cấp / Ưu tiên cao / Bình thường]
```

## Format ticket sự cố

```
[SỰ CỐ] Tiêu đề ngắn gọn

Ngày/giờ: ___/___/___ lúc ______
Ca: Sáng / Chiều / Tối / Đêm
Nhân viên báo: _________________

MÔ TẢ:
[Chuyện gì xảy ra, phát hiện thế nào]

ẢNH HƯỞNG:
- Đơn hàng: [Mã đơn bị ảnh hưởng]
- Khách hàng: [Có/Không + mô tả]
- Thiết bị: [Máy số mấy nếu liên quan]

XỬ LÝ TẠM THỜI:
[Đã làm gì ngay lúc đó]

TRẠNG THÁI: 🔴 Mở / 🟡 Đang xử lý / 🟢 Đã xong

NGƯỜI PHỤ TRÁCH: _______________
DEADLINE: ___/___/___
```

## Ví dụ

```
[SỰ CỐ] Máy sấy số 2 không lên nhiệt

Ngày/giờ: 22/04/2026 lúc 02:30
Ca: Đêm
Nhân viên báo: Minh

MÔ TẢ:
Máy sấy số 2 chạy bình thường nhưng không nóng,
đồ sau 90 phút vẫn còn ẩm.

ẢNH HƯỞNG:
- Đơn hàng: #0441, #0442 bị delay 2 tiếng
- Khách hàng: Đã báo 2 khách lấy trễ hơn 1 tiếng

XỬ LÝ TẠM THỜI:
Chuyển đồ sang máy sấy số 1 và 3.

TRẠNG THÁI: 🟡 Đang xử lý
NGƯỜI PHỤ TRÁCH: Quản lý ca sáng
DEADLINE: 23/04/2026
```
