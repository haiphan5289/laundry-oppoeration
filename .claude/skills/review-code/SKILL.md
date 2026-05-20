---
name: review-code
description: Review quy trình vận hành Tiệm Giặt Sấy 24h — kiểm tra SOP có đầy đủ, hợp lý, dễ thực hiện không. Dùng trước khi triển khai quy trình mới hoặc sau khi có sự cố để cải thiện.
model: sonnet
effort: medium
---

# Review Quy Trình Vận Hành

## Tiêu chí review SOP

### Tính đầy đủ
- [ ] Có đủ các bước từ đầu đến cuối không?
- [ ] Có cover các tình huống ngoại lệ không?
- [ ] Có chỉ rõ người thực hiện từng bước không?

### Tính rõ ràng
- [ ] Nhân viên mới có hiểu được không?
- [ ] Các bước có thứ tự logic không?
- [ ] Có từ ngữ mơ hồ, khó hiểu không?

### Tính khả thi
- [ ] Thời gian thực tế có đúng không?
- [ ] Nhân viên có đủ kỹ năng thực hiện không?
- [ ] Thiết bị/nguyên liệu có luôn sẵn không?

### Tính an toàn
- [ ] Đồ của khách có được bảo vệ không?
- [ ] Có bước kiểm tra chất lượng trước khi giao không?
- [ ] Có quy trình xử lý khi phát hiện lỗi không?

## Format review

```
REVIEW QUY TRÌNH: [Tên quy trình]
Người review: _____________ Ngày: ___/___/___

✅ ĐẠT:
- 
- 

⚠️ CẦN CẢI THIỆN:
- 
- 

❌ VẤN ĐỀ NGHIÊM TRỌNG:
- 

ĐỀ XUẤT SỬA ĐỔI:
1. 
2. 

KẾT LUẬN: ☐ Triển khai được  ☐ Cần sửa trước  ☐ Thiết kế lại
```

## Tần suất review định kỳ

- **Sau mỗi sự cố lớn**: Review quy trình liên quan ngay
- **Hàng tháng**: Review các quy trình có nhiều phàn nàn
- **Hàng quý**: Review toàn bộ SOP của tiệm

## Ví dụ

**Input**: Review quy trình "Nhận đồ qua shipper" vừa được viết mới.

```
REVIEW QUY TRÌNH: Nhận đồ qua shipper
Người review: Lan  Ngày: 22/04/2026

✅ ĐẠT:
- Có bước xác nhận địa chỉ giao lại
- Có bước chụp ảnh đồ khi nhận từ shipper
- Chỉ rõ nhân viên ca phụ trách

⚠️ CẦN CẢI THIỆN:
- Chưa nói rõ ai chịu trách nhiệm nếu shipper giao nhầm đồ cho tiệm khác
- Không có bước kiểm tra tình trạng đồ trước mặt shipper trước khi ký nhận

❌ VẤN ĐỀ NGHIÊM TRỌNG:
- Không có quy định thu tiền cọc qua kênh nào — rủi ro tranh chấp mất cọc

ĐỀ XUẤT SỬA ĐỔI:
1. Thêm bước: chụp ảnh đồ + ký xác nhận với shipper trước khi nhận vào tiệm
2. Thêm quy định: cọc chỉ thu qua chuyển khoản có ảnh màn hình xác nhận

KẾT LUẬN: ☑ Cần sửa trước  (sửa xong chạy thử 3 đơn trước khi triển khai chính thức)
```
