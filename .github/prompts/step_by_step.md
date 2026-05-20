# Hướng Dẫn Từng Bước Sử Dụng AI Cho Tiệm Giặt Sấy

## Bước 1: Xác định tình huống
Mô tả rõ tình huống đang gặp phải.

## Bước 2: Chọn prompt phù hợp

| Tình huống | Prompt |
|-----------|--------|
| Có sự cố cần xử lý ngay | `/ct-ai-persona-pattern` |
| Cần phân tích nguyên nhân | `/ct-ai-chain-of-thought-pattern` |
| Cần nhiều phương án | `/ct-ai-alternative-approaches-pattern` |
| Cần tạo quy trình mới | `/AI_generate_usecase_template` |
| Cần checklist kiểm tra | `/generate-tests` |
| Cần phân loại đồ | `/ct-ai-semantic-filter-pattern` |

## Bước 3: Cung cấp thông tin

```
TÌNH HUỐNG: [Mô tả]
CA: [Sáng/Chiều/Tối/Đêm]
ƯU TIÊN: [Cao/TB/Thấp]
CHI TIẾT: [Thông tin bổ sung]
```

## Bước 4: Thực hiện và ghi nhận
- Thực hiện theo hướng dẫn
- Ghi vào sổ ca
- Cập nhật quy trình nếu cần

## Ví dụ

**Tình huống**: Ca tối 23/04/2026, NV Hùng phát hiện máy sấy số 1 không lên nhiệt lúc 02:30, còn 2 đơn đang chờ sấy.

**Bước 1 — Xác định tình huống**:
```
Máy sấy số 1 chạy nhưng không nóng, đã chạy 15 phút.
Còn đơn #0471 (2.5kg) và #0472 (3kg) cần sấy trước 05:00.
```

**Bước 2 — Chọn prompt**:
→ Sự cố cần xử lý ngay → dùng `/ct-ai-persona-pattern`

**Bước 3 — Cung cấp thông tin**:
```
TÌNH HUỐNG: Máy sấy S1 không nóng lúc 02:30
CA: Đêm
ƯU TIÊN: Cao
CHI TIẾT: Còn 2 đơn #0471 và #0472, khách hẹn lấy sáng sớm
```

**Bước 4 — Thực hiện và ghi nhận**:
- Chuyển 2 đơn sang máy sấy S2 và S3
- Ghi vào sổ ca: "02:30 — S1 không nóng, đã chuyển đơn sang S2+S3. Báo kỹ thuật kiểm tra sáng"
- Nhắn quản lý qua Zalo để biết
