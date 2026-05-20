---
name: ct-scaffold
description: Tạo template barebone cho quy trình/tài liệu vận hành mới của Tiệm Giặt Sấy 24h. Dùng khi cần khung sườn nhanh cho SOP, checklist, phiếu, hoặc kế hoạch ca mà chưa có nội dung chi tiết.
model: sonnet
effort: low
---

# Tạo Template Vận Hành Nhanh

## Các loại template

### Template SOP (Quy trình chuẩn)
```
# [Tên quy trình]
Mục đích: 
Người thực hiện: 
Thời gian: 
Điều kiện áp dụng: 

## Các bước
1. 
2. 
3. 

## Xử lý ngoại lệ
- Nếu ...: 

## Tài liệu liên quan
- 
```

### Template Checklist Ca
```
# Checklist [Sáng/Chiều/Tối/Đêm]
Ngày: ___/___/___ NV: _____________

## Đầu ca
- [ ] 
- [ ] 

## Trong ca
- [ ] 
- [ ] 

## Cuối ca
- [ ] 
- [ ] 
```

### Template Kế Hoạch Tuần
```
# Kế Hoạch Tuần [Ngày]
Mục tiêu: 

| Ca | Thứ 2 | Thứ 3 | Thứ 4 | Thứ 5 | Thứ 6 | Thứ 7 | CN |
|----|-------|-------|-------|-------|-------|-------|-----|
| Sáng | | | | | | | |
| Chiều | | | | | | | |
| Tối | | | | | | | |
| Đêm | | | | | | | |

Ghi chú: 
```

## Ví dụ

**Yêu cầu**: Tạo nhanh checklist ca đêm cho nhân viên mới.

**Output sử dụng Template Checklist Ca**:

```
# Checklist Ca Đêm
Ngày: ___/___/___ NV: _____________

## Đầu ca (22:00–22:30)
- [ ] Nhận bàn giao từ ca chiều (đơn đang chạy, tiền mặt, ghi chú sự cố)
- [ ] Kiểm tra máy giặt 1–4 và máy sấy 1–3
- [ ] Kiểm tra bột giặt và nước xả còn đủ ca không

## Trong ca
- [ ] Gắn tag mã đơn lên từng máy đang chạy
- [ ] Không nhồi quá 80% công suất/máy
- [ ] Nhắn tin khách khi đồ xong (trước giờ hẹn 30 phút)
- [ ] Ghi sổ nếu phát sinh sự cố

## Cuối ca (05:30–06:00)
- [ ] Gấp và đóng gói đơn đã xong
- [ ] Đếm tiền mặt khớp với số đơn đã thu
- [ ] Ghi báo cáo ca, bàn giao cho ca sáng
- [ ] Ghi chú sự cố (nếu có) vào sổ bàn giao
```

Thời gian tạo: 3 phút — sẵn sàng in và dùng ngay.
