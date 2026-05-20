# Tiệm Giặt Sấy 24h — Project Overview

## Tổng quan

Dự án **Tiệm Giặt Sấy 24h** là hệ thống tài liệu vận hành và bộ AI assistant hỗ trợ quản lý tiệm giặt sấy hoạt động 24/7. Mục tiêu là chuẩn hóa quy trình, giảm sai sót vận hành, và hỗ trợ nhân viên xử lý tình huống nhanh chóng.

---

## Cấu trúc dự án

```
laundry-oppoeration/
├── .claude/
│   ├── agents/          — AI agents chuyên biệt
│   ├── skills/          — Bộ skills vận hành (27 skills)
│   └── settings.json    — Cấu hình Claude Code
└── .github/
    └── prompts/         — Prompt templates (48 files)
```

---

## Mô hình vận hành

### Ca làm việc
| Ca | Giờ | Nhân viên |
|----|-----|-----------|
| Sáng | 06:00 – 14:00 | 1–2 người |
| Chiều | 14:00 – 22:00 | 1–2 người |
| Tối | 22:00 – 06:00 | 1 người |

### Thiết bị
- **Máy giặt**: 4 máy (8–10 kg/máy)
- **Máy sấy**: 3 máy (8–10 kg/máy)
- **Bàn là hơi**: 1 máy

---

## Dịch vụ

| Dịch vụ | Đơn vị | Thời gian |
|---------|--------|-----------|
| Giặt thường | kg | 3–4 tiếng |
| Giặt nhanh | kg | 1.5–2 tiếng |
| Giặt + Sấy | kg | 4–5 tiếng |
| Giặt hấp | món | 2–3 tiếng |
| Giặt đặc biệt (len, lụa) | món | 3–4 tiếng |
| Chăn, mền, gối | cái | 4–6 tiếng |

---

## Quy trình cốt lõi

```
NHẬN ĐỒ → PHÂN LOẠI → GIẶT → SẤY → GẤP/HẤP → ĐÓNG GÓI → GIAO
```

Chi tiết từng bước xem: `.claude/skills/ct-feature-pipeline/SKILL.md`

---

## AI Skills (27 skills)

| Skill | Chức năng |
|-------|-----------|
| `ct-bugfix-skill` | Xử lý sự cố: máy hỏng, đồ hư, tính tiền sai |
| `ct-feature-pipeline` | Pipeline xử lý đơn hàng end-to-end |
| `ct-generate-usecase` | Tạo SOP nghiệp vụ mới |
| `ct-module` | Thiết kế module vận hành mới |
| `ct-quality-engineer` | Audit chất lượng và KPI |
| `ct-swiftui-expert-skill` | Kỹ thuật giặt chuyên sâu, bảo dưỡng máy |
| `ct-target` | KPI và báo cáo ca |
| `ct-theme` | Nhận diện thương hiệu |
| `ct-cell` | Mẫu phiếu nhận/giao/kiểm tra |
| `ct-chotot-module-context` | Context tổng quan tiệm |
| `ct-semantic-filter` | Phân loại đồ giặt |
| `ct-service` | Thiết kế dịch vụ mới |
| `ct-repository` | Quản lý kho vật tư |
| `review-code` | Review quy trình vận hành |
| `swiftui-design-system` | Bảng giá và danh mục dịch vụ |
| `ct-alternative-approaches` | Đề xuất nhiều phương án xử lý |
| `ct-chain-of-thought` | Phân tích tình huống từng bước |
| `ct-flipped-interaction` | Hỏi clarifying questions |
| `ct-anti-hallucination` | Guardrails xác minh thông tin |
| `ct-ai-persona-pattern` | Persona quản lý vận hành |
| `ct-scaffold` | Template barebone quy trình |
| `ct-handle-usecase` | Bổ sung bước vào quy trình có sẵn |
| `ct-figma-implement-design` | Thiết kế layout tiệm |
| `ct-figma-storyboard` | Sơ đồ quy trình flowchart |
| `ct-unittest` | Kiểm tra quy trình trước triển khai |
| `cocoapods-to-spm` | Nâng cấp thiết bị/quy trình |
| `ct-jira-patch` | Ghi nhận và theo dõi sự cố |

---

## KPI Vận Hành

| Chỉ số | Mục tiêu |
|--------|---------|
| On-time rate | ≥ 90% |
| Tỷ lệ khiếu nại | ≤ 2% |
| Hiệu suất máy | ≥ 70% giờ ca |
| Đánh giá 5 sao | ≥ 80% đơn |

---

## Quy tắc vận hành quan trọng

1. **Ghi nhận trước hành động** — chụp ảnh, ghi sổ trước khi xử lý đồ bị hư
2. **Thông báo khách sớm** — delay phải báo trước 30 phút
3. **Thẩm quyền rõ ràng** — giảm giá > 10% cần quản lý duyệt
4. **Bàn giao đầy đủ** — không để sự cố qua ca mà không ghi chú

---

Setup Nước & Bơm Tăng Áp – Tiệm Giặt Sấy

Thiết bị hiện tại
 • 2 Máy giặt Electrolux UltimateCare 100 – 9kg
 • 2 Máy sấy Electrolux UltimateCare 9kg EDV904H3WC
 • Máy sấy khoảng 2250W/máy
 • Điện hiện tại: 1 pha
 • Bồn nước riêng 500L
 • Bồn đặt cao khoảng 2–3m

⸻

Tình trạng hiện tại

Trước đây:
 • dùng chung nguồn nước với chủ nhà
 • chủ nhà dùng nước thì áp yếu
 • lúc chủ nhà không dùng thì áp mạnh

Sau khi lắp bồn:
 • nước ổn định hơn
 • nhưng áp vẫn chưa mạnh
 • cần tăng áp cho máy giặt hoạt động ổn định

⸻

Giải pháp đề xuất

Máy bơm phù hợp

Awashi AS-200A – Bơm tăng áp điện tử 2 in 1

Thông số:
 • Công suất: 200W
 • Cột áp: 28m
 • Hút sâu: 8.5m
 • Lưu lượng: 2.0m³/h
 • Họng hút xả: 34
 • Có chống chạy khô
 • Có tăng áp điện tử thông minh
 • Có thể vừa tăng áp vừa hút đẩy

Đánh giá:
 • phù hợp tiệm giặt mini 2–4 máy
 • ổn định hơn bơm mini dân dụng
 • phù hợp máy giặt Electrolux
 • chạy êm hơn relay cơ
 • phù hợp khi nước đầu vào không ổn định

⸻

Khuyến nghị lắp đặt

Sơ đồ nên lắp:

Nước thủy cục
↓
Bồn 500L
↓
Van khóa
↓
Lọc cặn inox
↓
Máy bơm Awashi AS-200A
↓
Ống chính phi 27
↓
Chia nhánh xuống máy giặt

⸻

Khuyến nghị đường ống
 • Ống chính: PVC phi 27
 • Nhánh xuống máy: phi 21
 • Không nên dùng toàn phi 21

⸻

Lưu ý quan trọng

Bắt buộc nên có:
 • lọc cặn trước bơm
 • van khóa trước và sau bơm
 • kê cao su chống rung
 • tránh treo trực tiếp lên tường mỏng

⸻

Mục tiêu setup
 • áp nước ổn định
 • máy giặt không báo lỗi cấp nước
 • chạy đồng thời 2 máy vẫn đủ áp
 • dễ nâng cấp thêm máy sau n

## Liên kết tài liệu

- Quy trình chuẩn: `.claude/skills/ct-feature-pipeline/SKILL.md`
- Mẫu phiếu: `.claude/skills/ct-cell/SKILL.md`
- Bảng giá: `.claude/skills/swiftui-design-system/SKILL.md`
- Xử lý sự cố: `.claude/skills/ct-bugfix-skill/SKILL.md`
- KPI & Báo cáo: `.claude/skills/ct-target/SKILL.md`
- Prompt templates: `.github/prompts/README.md`
