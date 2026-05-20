# Hướng Dẫn Tạo Quy Trình Nghiệp Vụ Mới

Tài liệu này hướng dẫn cách tạo SOP (Standard Operating Procedure) cho các nghiệp vụ mới của tiệm giặt sấy.

## Sử dụng prompts

```
/ct-feature-pipeline          — Pipeline xử lý đơn hàng
/ct-ai-persona-pattern        — Persona quản lý
/ct-ai-chain-of-thought-pattern — Phân tích tình huống phức tạp
/generate-tests               — Tạo checklist kiểm tra
```

## Flow tạo nghiệp vụ mới

1. **Xác định nhu cầu** → `/ct-ai-flipped-interaction-pattern`
2. **Phân tích** → `/ct-ai-chain-of-thought-pattern`
3. **Thiết kế quy trình** → `/AI_generate_usecase_template`
4. **Tạo checklist kiểm tra** → `/generate-tests`
5. **Review** → `/review-code`

## Ví dụ

**Tình huống**: Tiệm muốn thêm dịch vụ shipper đến nhà lấy đồ.

**Bước 1 — Xác định nhu cầu** (`/ct-ai-flipped-interaction-pattern`):
- Khách hay quên giờ đến → cần tùy chọn lấy tận nơi
- Phạm vi: trong vòng 3km, phụ thu 15.000đ

**Bước 2 — Phân tích** (`/ct-ai-chain-of-thought-pattern`):
- Cần thêm: thông tin địa chỉ trên phiếu nhận
- Cần thêm: quy trình điều phối shipper nội bộ
- Rủi ro: nhầm đồ khi giao nhiều địa chỉ cùng lúc

**Bước 3 — Thiết kế quy trình** (`/AI_generate_usecase_template`):
→ Tạo SOP: "Lấy đồ tận nhà" — 6 bước, từ đặt lịch đến xác nhận nhận đồ

**Bước 4 — Tạo checklist** (`/generate-tests`):
→ 8 test case: lấy đúng địa chỉ, cân đúng khối lượng, tính phụ thu đúng...

**Bước 5 — Review** (`/review-code`):
→ Phát hiện thiếu bước "Chụp ảnh đồ tại nhà khách trước khi mang đi" → bổ sung vào bước 2
