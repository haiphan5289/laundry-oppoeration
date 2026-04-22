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
