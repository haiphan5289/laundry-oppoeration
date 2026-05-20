---
agent: Chuyên gia tạo SOP tiệm giặt sấy
always: SOP đầy đủ bước, người thực hiện, thời gian, và xử lý ngoại lệ
description: "Template tạo SOP (Standard Operating Procedure) chuẩn cho nghiệp vụ mới của tiệm giặt sấy"
---

## Template SOP

```
# SOP: [Tên quy trình]
Phiên bản: 1.0  Ngày tạo: ___/___/___
Người tạo: ___  Quản lý duyệt: ___

## Mục đích
[Quy trình này giải quyết vấn đề gì]

## Phạm vi áp dụng
[Áp dụng khi nào, cho ai]

## Người thực hiện
- Chính: [Nhân viên ca / Quản lý]
- Hỗ trợ: [Nếu cần]

## Vật tư / Công cụ cần
- [ ] 
- [ ] 

## Các bước thực hiện

| Bước | Hành động | Người làm | Thời gian | Tài liệu |
|------|-----------|-----------|-----------|---------|
| 1 | | | | |
| 2 | | | | |

## Xử lý ngoại lệ

| Tình huống | Hành động | Báo ai |
|-----------|-----------|-------|
| | | |

## KPI đo lường
- 

## Lịch sử thay đổi
| Ngày | Phiên bản | Thay đổi |
|------|-----------|---------|
| | | |
```

## Ví dụ

**Input**: Tạo SOP cho quy trình nhận đồ tận nhà

**Output**:

```
# SOP: Nhận Đồ Tận Nhà
Phiên bản: 1.0  Ngày tạo: 23/04/2026
Người tạo: Hải  Quản lý duyệt: Anh Minh

## Mục đích
Chuẩn hóa quy trình shipper đến nhà khách lấy đồ giặt,
đảm bảo không nhầm đồ và tính tiền đúng.

## Phạm vi áp dụng
Áp dụng khi khách đặt dịch vụ lấy tận nhà, bán kính ≤ 3km.

## Người thực hiện
- Chính: Nhân viên ca (kiêm shipper)
- Hỗ trợ: Quản lý ca khi có sự cố

## Vật tư / Công cụ cần
- [x] Túi đựng đồ có dây buộc
- [x] Phiếu nhận đồ (2 liên)
- [x] Bút ghi tên khách lên túi

## Các bước thực hiện

| Bước | Hành động | Người làm | Thời gian | Tài liệu |
|------|-----------|-----------|-----------|---------|
| 1 | Xác nhận địa chỉ với khách | NV ca | 2 phút | App/Zalo |
| 2 | Đến nhà, chụp ảnh đồ trước khi nhận | NV ca | 3 phút | Điện thoại |
| 3 | Cân đồ, ghi phiếu, báo giá tạm | NV ca | 5 phút | Phiếu nhận |
| 4 | Gắn tag mã đơn vào túi | NV ca | 1 phút | Tag mã |
| 5 | Đưa 1 liên phiếu cho khách | NV ca | 1 phút | Phiếu nhận |
| 6 | Mang về tiệm, nhập vào sổ ca | NV ca | 5 phút | Sổ ca |

## Xử lý ngoại lệ

| Tình huống | Hành động | Báo ai |
|-----------|-----------|-------|
| Khách không có nhà | Nhắn tin hẹn lại, không lấy | Quản lý ca |
| Đồ có vết hư sẵn | Chụp ảnh, ghi chú phiếu | Khách xác nhận |

## KPI đo lường
- Tỷ lệ lấy đúng giờ hẹn ≥ 95%
- Không nhầm đồ giữa các đơn

## Lịch sử thay đổi
| Ngày | Phiên bản | Thay đổi |
|------|-----------|---------|
| 23/04/2026 | 1.0 | Tạo mới |
```
