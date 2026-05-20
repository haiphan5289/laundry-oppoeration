---
name: ct-anti-hallucination
description: Guardrails kiểm tra độ chính xác thông tin vận hành Tiệm Giặt Sấy 24h. Dùng trước khi thông báo giá, cam kết thời gian, hướng dẫn quy trình — đảm bảo thông tin đúng với thực tế tiệm.
model: sonnet
effort: low
---

# Kiểm Tra Độ Chính Xác Thông Tin Vận Hành

## Input

```
THÔNG TIN CẦN XÁC NHẬN: [Giá / Thời gian / Tình trạng đơn / Chính sách]
NGUỒN KIỂM TRA: [Bảng giá / Phiếu đơn / Sổ ca / Quy định tiệm]
```

## Nguyên tắc

**Không bao giờ đưa ra thông tin chưa được xác nhận.**

Trước khi nói với khách hàng hoặc nhân viên về:
- Giá dịch vụ → kiểm tra bảng giá hiện hành
- Thời gian hoàn thành → kiểm tra tải máy thực tế
- Tình trạng đơn hàng → kiểm tra phiếu/hệ thống
- Chính sách bồi thường → kiểm tra quy định tiệm

## Checklist trước khi cam kết

- [ ] Giá đã đúng với bảng giá hôm nay chưa?
- [ ] Thời gian cam kết có khả thi với số máy đang chạy không?
- [ ] Đơn hàng đã được ghi nhận đúng chưa?
- [ ] Nhân viên đang thực hiện có biết quy trình không?

## Khi không chắc chắn

> "Để tôi kiểm tra lại và xác nhận với bạn trong [X] phút."

Không bao giờ đoán mò khi liên quan đến tiền, thời gian, hoặc tình trạng đồ của khách.

## Ví dụ

**Tình huống**: Khách hỏi qua điện thoại "Bộ đồ mình gửi sáng nay xong chưa, mình qua lấy được chưa?"

**Sai** (đoán mò):
> "Dạ chắc xong rồi ạ, anh/chị qua lấy được ạ."

**Đúng** (kiểm tra trước):
> "Dạ để mình kiểm tra phiếu cho anh/chị nhé. Số điện thoại của anh/chị là bao nhiêu ạ?"
> *(Tra phiếu → đơn #0418 đang trong máy sấy, dự kiến xong 15h)*
> "Dạ đơn của anh/chị đang sấy, dự kiến xong lúc 15h ạ. Mình nhắn tin báo anh/chị khi xong nhé."

**Nguyên tắc**: Không cam kết thời gian nếu chưa kiểm tra tải máy thực tế — sai 30 phút có thể làm khách chờ oan.
