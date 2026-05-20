---
name: ct-unittest
description: Kiểm tra và đánh giá quy trình vận hành Tiệm Giặt Sấy 24h — checklist kiểm tra máy móc, thử nghiệm quy trình mới, kiểm định chất lượng dịch vụ trước khi triển khai chính thức.
model: sonnet
effort: medium
---

# Kiểm Tra Quy Trình Vận Hành

## Checklist kiểm tra máy móc đầu ca

### Máy giặt
- [ ] Cửa kính không bị nứt, gioăng cao su nguyên vẹn
- [ ] Ngăn đựng bột giặt sạch, không đóng cặn
- [ ] Không có mùi lạ bên trong lồng
- [ ] Chạy thử chu kỳ xả — nước thoát bình thường
- [ ] Không có tiếng kêu lạ khi chạy

### Máy sấy
- [ ] Lint trap (lưới lọc xơ) đã vệ sinh
- [ ] Ống thoát hơi không bị tắc
- [ ] Máy đạt nhiệt độ cài đặt sau 5 phút
- [ ] Không có mùi khét khi chạy

## Kiểm tra quy trình mới trước triển khai

### Bước 1 — Chạy thử nội bộ
- Thực hiện quy trình với đơn giả lập
- Ghi lại thời gian thực tế từng bước
- So sánh với thời gian dự kiến

### Bước 2 — Xác định điểm nghẽn
- Bước nào mất nhiều thời gian nhất?
- Bước nào dễ nhầm lẫn nhất?
- Tình huống ngoại lệ nào chưa cover?

### Bước 3 — Chạy thử với khách thật
- Chọn 3–5 đơn đơn giản để thử
- Thu thập feedback từ nhân viên thực hiện
- Ghi nhận vấn đề phát sinh

### Bước 4 — Điều chỉnh và triển khai
- Cập nhật quy trình dựa trên thực tế
- Đào tạo lại nhân viên nếu cần
- Theo dõi 1 tuần đầu sau triển khai

## Checklist trước khi triển khai dịch vụ mới

- [ ] SOP đã được viết và review
- [ ] Nhân viên đã được đào tạo
- [ ] Biểu mẫu/phiếu đã sẵn sàng
- [ ] Bảng giá đã cập nhật
- [ ] Thiết bị/nguyên liệu đủ
- [ ] Kịch bản xử lý sự cố đã có

## Ví dụ

**Quy trình mới cần test**: Nhận đồ qua shipper (khách không đến trực tiếp)

**Bước 1 — Chạy thử nội bộ** (22/04/2026, NV: Minh):

Giả lập đơn: Minh đóng vai shipper mang túi đồ đến, NV Lan đóng vai nhân viên tiếp nhận.

Phát hiện:
- Bước "ghi địa chỉ giao lại" mất 5 phút vì không có trường trên phiếu hiện tại
- Bước "thu cọc" — shipper không biết cách xác nhận → cần quy định cụ thể

**Bước 2 — Điểm nghẽn**:
- Phiếu nhận đồ thiếu ô địa chỉ giao lại và giờ hẹn giao
- Chưa có quy định ai giữ tiền cọc khi nhận qua shipper

**Bước 3 — Điều chỉnh trước khi chạy thử khách thật**:
- Cập nhật phiếu: thêm ô "Địa chỉ giao" + "Giờ hẹn giao"
- Bổ sung SOP: cọc thu qua chuyển khoản trước, không dùng tiền mặt qua shipper

**Bước 4 — Kết luận**: Quy trình đạt sau 2 điều chỉnh. Chạy thử 3 đơn thật từ ngày 24/04/2026, theo dõi 1 tuần.
