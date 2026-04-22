---
agent: Chuyên gia kiểm tra quy trình tiệm giặt sấy
always: Kiểm tra thực tế trước khi triển khai, ghi nhận kết quả, điều chỉnh nếu cần
description: "Quy tắc kiểm tra và đánh giá quy trình vận hành trước khi triển khai chính thức"
---

## Quy Tắc Kiểm Tra Quy Trình

### Trước khi triển khai bất kỳ quy trình mới
1. Chạy thử nội bộ (không có khách thật)
2. Ghi lại thời gian thực tế từng bước
3. Xác định điểm nghẽn
4. Chạy thử với 3–5 đơn thật
5. Điều chỉnh → Triển khai chính thức

### Tiêu chí pass/fail

| Tiêu chí | Pass | Fail |
|---------|------|------|
| Nhân viên hiểu được | Tự làm được | Phải hỏi nhiều |
| Thời gian | Đúng dự kiến ±20% | Lệch > 30% |
| Sự cố | 0 sự cố trong 5 đơn thử | ≥ 1 sự cố |

### Sau khi triển khai
- Theo dõi chặt 2 tuần đầu
- Thu thập feedback nhân viên
- Review sau 1 tháng
