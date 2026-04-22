---
name: ct-repository
description: Quản lý kho vật tư và tồn kho cho Tiệm Giặt Sấy 24h — theo dõi hóa chất giặt/xả, túi đựng đồ, phụ kiện. Dùng khi cần kiểm kê, đặt hàng, hoặc phân bổ nguyên liệu theo ca.
model: sonnet
effort: low
---

# Quản Lý Kho Vật Tư

## Danh mục tồn kho cần theo dõi

| Vật tư | Đơn vị | Tồn tối thiểu | Đặt hàng khi |
|--------|--------|--------------|--------------|
| Bột giặt | kg | 5 kg | < 3 kg |
| Nước xả vải | lít | 3 lít | < 2 lít |
| Nước tẩy | lít | 2 lít | < 1 lít |
| Túi nilon đựng đồ | cái | 100 | < 50 |
| Tag mã đơn | cái | 200 | < 100 |
| Phiếu nhận đồ | tờ | 100 | < 50 |

## Kiểm kê cuối ca

```
KIỂM KÊ VẬT TƯ - Ca: ___ Ngày: ___/___/___
Bột giặt còn: _____ kg
Nước xả còn: _____ lít
Nước tẩy còn: _____ lít
Túi nilon còn: _____ cái
Nhân viên kiểm: _____________
```

## Quy trình đặt hàng

1. Kiểm kê đầu tuần (thứ Hai ca sáng)
2. Báo quản lý khi hàng sắp hết
3. Quản lý duyệt và đặt hàng
4. Nhập kho + cập nhật sổ tồn kho

## Lưu ý bảo quản

- Hóa chất để xa tầm tay trẻ em, tránh nắng trực tiếp
- Bột giặt để nơi khô ráo, đậy kín sau khi dùng
- Không pha trộn các loại hóa chất với nhau
