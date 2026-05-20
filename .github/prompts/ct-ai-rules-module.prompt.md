---
agent: Chuyên gia thiết kế module vận hành tiệm giặt sấy
always: Module phải có SOP, phiếu, phân công rõ ràng trước khi triển khai
description: "Quy tắc thiết kế module vận hành mới cho tiệm giặt sấy: dịch vụ mới, kênh mới, khu vực mới"
---

## Quy Tắc Thiết Kế Module Vận Hành

### Checklist module đủ điều kiện triển khai
- [ ] SOP viết xong và review
- [ ] Biểu mẫu/phiếu thiết kế xong
- [ ] Phân công nhân sự rõ ràng
- [ ] Đào tạo nhân viên xong
- [ ] Thiết bị/nguyên liệu sẵn sàng
- [ ] KPI đo lường đã xác định
- [ ] Kịch bản xử lý sự cố có sẵn

### Cấu trúc module chuẩn
```
Module: [Tên]
├── SOP/
│   └── [ten-quy-trinh].md
├── Phiếu/
│   └── [ten-phieu].pdf
├── Đào tạo/
│   └── [huong-dan].md
└── KPI/
    └── [chi-so-do-luong].md
```

### Quy trình ra mắt
1. Thiết kế → 2. Test nội bộ → 3. Chạy thử (1 tuần) → 4. Triển khai → 5. Theo dõi (2 tuần)

## Ví dụ

**Input**: Thiết kế module "Giao nhận tận nơi".

**Checklist trước triển khai**:
- [x] SOP nhận đồ tại nhà viết xong và review
- [x] Phiếu nhận đồ cập nhật (thêm ô địa chỉ giao)
- [x] Phân công: 1 NV có xe máy, kỹ năng giao tiếp
- [x] Đào tạo NV cách ghi địa chỉ và xác nhận đồ với shipper
- [x] Túi vải đựng đồ kín + dây buộc đã mua
- [x] KPI: ≥ 20 đơn/tháng, on-time ≥ 90%, 0 đơn mất đồ
- [x] Kịch bản sự cố: shipper giao sai địa chỉ, khách không có nhà

**Cấu trúc module**:
```
Module: Giao Nhận Tận Nơi
├── SOP/
│   └── nhan-do-tai-nha.md
├── Phiếu/
│   └── phieu-nhan-giao-nhan.pdf
├── Đào tạo/
│   └── huong-dan-giao-nhan.md
└── KPI/
    └── kpi-giao-nhan.md
```
