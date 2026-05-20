---
name: ct-bugfix-skill
description: Xử lý sự cố vận hành Tiệm Giặt Sấy 24h — máy hỏng, đồ mất/hư/co rút, tính tiền sai, khách khiếu nại, nhân viên vắng đột xuất. Dùng khi có sự cố ảnh hưởng đến dịch vụ hoặc khách hàng.
model: sonnet
effort: medium
---

# Xử Lý Sự Cố Vận Hành

## Input

```
TÌNH HUỐNG: [Mô tả sự cố xảy ra]
CA: [Sáng / Chiều / Tối / Đêm]
ĐỐI TƯỢNG ẢNH HƯỞNG: [Máy số mấy / Đơn hàng / Khách hàng]
```

## Phân loại sự cố

### 🔴 Khẩn cấp (xử lý trong 15 phút)
- Máy giặt/sấy hỏng giữa chừng, đồ đang bên trong
- Cúp điện, rò rỉ nước
- Không tìm thấy đồ của khách
- Đồ bị hư hỏng nặng (cháy, co rút, phai màu)

### 🟡 Ưu tiên cao (xử lý trong 1 giờ)
- Tính tiền sai
- Máy không đúng công suất
- Thiếu hóa chất giữa ca
- Nhân viên vắng không báo trước

### 🟢 Bình thường (xử lý trong ca)
- Đơn bị delay
- Khách phàn nàn đồ chưa sạch
- Tắc nghẽn nhiều đơn cùng lúc

## Quy trình xử lý

1. **Xác nhận** — ghi nhận thời điểm, đơn bị ảnh hưởng, khách liên quan
2. **Khoanh vùng** — máy móc / con người / quy trình / nguyên liệu
3. **Xử lý tạm thời** — bảo vệ đồ khách, thông báo khách, chuyển dự phòng
4. **Xử lý triệt để** — gọi kỹ thuật, bồi thường nếu cần, ghi sổ sự cố
5. **Phòng ngừa** — tìm nguyên nhân gốc, điều chỉnh quy trình

## Xử lý theo loại

### Đồ bị hư hỏng
- Chụp ảnh ngay trước khi làm gì khác
- Xác định lỗi do tiệm hay do chất liệu đồ
- Báo quản lý → liên hệ khách → đề xuất bồi thường

### Máy hỏng
- Dừng máy, không tự sửa
- Lấy đồ ra nếu an toàn
- Gọi kỹ thuật viên, treo bảng "Đang bảo trì"

### Tính tiền sai
- Đối chiếu phiếu nhận đồ gốc với bảng giá
- Xin lỗi khách, điều chỉnh ngay
- Ghi nhận để kiểm tra lại quy trình

## Ví dụ

**Tình huống**: 2h sáng ca đêm — máy giặt số 1 dừng giữa chừng, đèn báo lỗi E3 (mất cân bằng), đồ của đơn #0318 đang bên trong.

**Xử lý**:
1. Dừng máy hoàn toàn, không cố khởi động lại ngay
2. Mở cửa máy, lấy đồ ra — đồ còn ướt, chưa hoàn thành chu kỳ xả
3. Chụp ảnh trạng thái đồ và màn hình lỗi
4. Chuyển đồ sang máy giặt số 3 (đang trống), chạy lại chu kỳ xả + vắt
5. Ghi vào sổ sự cố: thời điểm, mã lỗi, đơn bị ảnh hưởng
6. Nhắn quản lý: "Máy 1 lỗi E3 lúc 02:15. Đơn #0318 đã chuyển sang máy 3. Dự kiến xong 03:00. Cần gọi kỹ thuật sáng mai."
7. Treo bảng "Đang bảo trì" lên máy số 1
