---
name: ct-chain-of-thought
description: Phân tích từng bước tình huống phức tạp trong vận hành Tiệm Giặt Sấy 24h. Dùng khi cần ra quyết định quan trọng, tìm nguyên nhân gốc rễ sự cố tái diễn, hoặc thiết kế cải tiến quy trình lớn.
model: sonnet
effort: high
---

# Phân Tích Tình Huống Từng Bước

## Input

```
TÌNH HUỐNG: [Mô tả vấn đề cần phân tích]
TẦN SUẤT: [Lần đầu / Tái diễn / Thường xuyên]
DỮ LIỆU QUAN SÁT: [Số liệu, thời điểm, nhân viên liên quan]
```

## Khi nào dùng
- Sự cố xảy ra nhiều lần không rõ nguyên nhân
- Cần quyết định thay đổi quy trình lớn
- Tối ưu hóa công suất/doanh thu tiệm
- Xử lý tranh chấp với khách hàng phức tạp

## Framework phân tích

### Bước 1 — Mô tả tình huống
> Chuyện gì đang xảy ra? Khi nào? Bao thường xuyên?

### Bước 2 — Thu thập dữ liệu
> Số liệu cụ thể: đơn bị ảnh hưởng, tần suất, thời điểm, nhân viên liên quan

### Bước 3 — Xác định nguyên nhân (5 Whys)
> Tại sao xảy ra? → Tại sao? → Tại sao? → Tại sao? → Tại sao?

### Bước 4 — Phân tích tác động
> Ảnh hưởng đến: khách hàng / nhân viên / doanh thu / uy tín tiệm

### Bước 5 — Đề xuất giải pháp
> Giải pháp ngắn hạn (hôm nay) + dài hạn (quy trình)

### Bước 6 — Kế hoạch triển khai
> Ai làm? Làm gì? Deadline? Đo lường thế nào?

## Ví dụ

**Tình huống**: Mỗi cuối tuần đơn bị delay 2–3 tiếng.

1. **Dữ liệu**: Thứ 7–CN nhận 40–50 đơn/ngày, ngày thường 20–25 đơn
2. **Nguyên nhân**: Không đủ máy chạy song song trong giờ cao điểm
3. **Tác động**: Khách phàn nàn, nhân viên quá tải, tăng ca không lương
4. **Giải pháp ngắn hạn**: Giới hạn nhận đơn online cuối tuần
5. **Giải pháp dài hạn**: Thêm 1 máy giặt, hoặc tăng ca nhân viên cuối tuần
