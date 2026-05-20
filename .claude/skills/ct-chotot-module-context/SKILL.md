---
name: ct-chotot-module-context
description: Thông tin nền về Tiệm Giặt Sấy 24h — giờ mở cửa, bảng giá, quy trình chuẩn, phân công ca, thiết bị. Dùng khi cần context về tiệm để xử lý tình huống hoặc hỗ trợ nhân viên.
model: sonnet
effort: low
---

## Input

```
CÂU HỎI: [Câu hỏi hoặc tình huống cần tra cứu context tiệm]
```

# Context Vận Hành Tiệm Giặt Sấy 24h

## Thông tin tiệm

- **Giờ hoạt động**: 24/7
- **Ca làm việc**: Sáng (6h–14h) | Chiều (14h–22h) | Đêm (22h–6h)
- **Số nhân viên/ca**: 1–2 người

## Thiết bị

| Thiết bị | Số lượng | Công suất |
|----------|----------|-----------|
| Máy giặt | 4 | 8–10kg/máy |
| Máy sấy | 3 | 8–10kg/máy |
| Bàn là hơi | 1 | — |

## Bảng giá cơ bản

| Dịch vụ | Giá |
|---------|-----|
| Giặt thường (kg) | — |
| Giặt nhanh (kg) | — |
| Giặt + Sấy (kg) | — |
| Giặt hấp (món) | — |
| Giặt khô (món) | — |

*(Cập nhật giá thực tế vào đây)*

## Quy trình chuẩn

### Nhận đồ
1. Cân đồ → ghi phiếu → ghi nhận tình trạng đặc biệt
2. Phân loại: màu tối/sáng, vải đặc biệt
3. Gắn tag mã đơn vào túi đồ

### Giặt - Sấy
1. Chạy theo đúng chương trình cho từng loại vải
2. Không nhồi quá 80% công suất máy
3. Kiểm tra đồ sau khi sấy trước khi gấp

### Giao đồ
1. Đối chiếu phiếu → kiểm tra đủ đồ
2. Thu tiền → giao phiếu → xin đánh giá

## Quy định bồi thường

- Đồ bị hư do tiệm: bồi thường theo giá trị thực tế
- Đồ mất: bồi thường theo thỏa thuận với quản lý
- Không nhận bồi thường nếu khách không ghi nhận tình trạng ban đầu

## Ví dụ

**Tình huống 1**: Khách hỏi "5h sáng có nhân viên không?"

Tra context → Ca đêm 22h–6h vẫn còn nhân viên đến 6h.
Trả lời: "Dạ tiệm mình mở 24/7, anh/chị đến 5h vẫn có nhân viên tiếp nhận ạ."

**Tình huống 2**: Nhân viên mới hỏi "Ca tối mình một mình vận hành mấy máy được?"

Tra context → 4 máy giặt + 3 máy sấy, ca tối 1–2 người.
Trả lời: "Ca tối thường 1–2 người, tổng có 4 máy giặt và 3 máy sấy. Không nhồi quá 80% công suất/máy, tức mỗi máy tối đa 8kg. Tối đa chạy song song 4 mẻ giặt + 3 mẻ sấy cùng lúc."

**Tình huống 3**: Khách hỏi giá

Tra context → bảng giá để trống, cần cập nhật giá thực tế.
Thông báo: "Cần điền giá thực tế vào bảng giá trong file context trước khi báo khách."
