---
name: ct-anti-hallucination
description: Guardrails kiểm tra độ chính xác thông tin vận hành Tiệm Giặt Sấy 24h. Dùng trước khi thông báo giá, cam kết thời gian, hướng dẫn quy trình — đảm bảo thông tin đúng với thực tế tiệm.
model: sonnet
effort: low
---

# Kiểm Tra Độ Chính Xác Thông Tin Vận Hành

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
