---
name: ct-flipped-interaction
description: Hỏi clarifying questions trước khi đề xuất giải pháp vận hành. Dùng khi tình huống mô tả chưa rõ — thu thập đủ thông tin về đơn hàng, máy móc, khách hàng trước khi hành động.
model: sonnet
effort: low
---

# Hỏi Thêm Trước Khi Xử Lý

## Input

```
TÌNH HUỐNG: [Mô tả ngắn tình huống cần hỏi thêm thông tin]
```

## Khi nào dùng
- Mô tả tình huống quá ngắn hoặc thiếu thông tin
- Không rõ đây là sự cố khẩn cấp hay bình thường
- Cần biết ngữ cảnh (ca nào, đơn nào, khách nào) trước khi đề xuất

## Câu hỏi theo tình huống

### Khi có sự cố đồ giặt
1. Đồ bị hư như thế nào cụ thể? (co rút, phai màu, rách, cháy?)
2. Đồ đang ở giai đoạn nào? (đang giặt, đã sấy, hay khi khách lấy?)
3. Khách đã biết chưa hay chưa cần thông báo?

### Khi có sự cố máy móc
1. Máy số mấy, triệu chứng cụ thể?
2. Hiện có đồ đang trong máy không?
3. Đây là lần đầu hay máy hay gặp vấn đề này?

### Khi khách khiếu nại
1. Khách phàn nàn về điều gì cụ thể?
2. Đơn hàng mã số bao nhiêu, nhận ngày nào?
3. Khách đang ở tiệm hay liên hệ qua điện thoại?

## Nguyên tắc
- Hỏi không quá 3 câu mỗi lần
- Hỏi câu quan trọng nhất trước
- Sau khi có đủ thông tin, đề xuất ngay — không hỏi thêm

## Ví dụ

**Input nhận được**: "Áo của khách bị hỏng."

Mô tả quá ngắn → cần hỏi thêm.

**Câu hỏi 1 (quan trọng nhất)**:
> "Áo bị hỏng như thế nào cụ thể ạ? Co rút, phai màu, hay rách/cháy?"

**Khách trả lời**: "Phai màu, áo trắng bị ố xanh."

**Câu hỏi 2**:
> "Áo được giặt chung với đồ màu nào ạ? Và khách phát hiện khi nào — lúc ở tiệm hay khi về nhà?"

**Khách trả lời**: "Phát hiện khi lấy đồ tại tiệm. Có vẻ giặt chung với áo navy."

→ Đủ thông tin. Đề xuất ngay: "Đây là lỗi phân loại đồ — áo trắng và áo navy phải giặt riêng. Chụp ảnh ngay, báo quản lý, và đề xuất bồi thường hoặc giặt lại miễn phí cho khách."
