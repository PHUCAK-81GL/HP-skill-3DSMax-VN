---
name: hp-max-vat-lieu-render
description: Gán vật liệu, UVW, ánh sáng, camera và render Corona (hoặc V-Ray) trong 3ds Max qua MCP hp-3dsmax. Dùng khi người dùng nói "render", "gán vật liệu", "vật liệu chưa thật", "ảnh bị cháy / tối", "đặt camera", "phối cảnh 3ds Max".
---

# Vật liệu và render

Đọc `hp-max-quy-uoc` trước. Không có công cụ render riêng: dùng `max_run_python` với script mẫu `examples/render_mau.py`, `examples/vat_lieu_v2.py`, `examples/tao_map.py`.

## Vật liệu (CoronaPhysicalMtl)
- Mọi bề mặt lớn có biến thiên: ảnh vân (`baseTexmap`) hoặc độ sần (`baseBumpTexmap`).
- Độ nhám gợi ý: gạch bóng 0.1–0.2, gỗ 0.35–0.5, sơn 0.7–0.8, vải 0.9–1.0, kim loại 0.25–0.4.
- Bo mềm cạnh bằng `CoronaRoundEdges` (2–6 mm).
- `UVWMap` kiểu box, kích thước theo tỷ lệ thật của ảnh; mỗi đối tượng một modifier.
- Ảnh vật liệu tự vẽ chỉ ở mức khá. Muốn thật hơn: Chaos Cosmos hoặc ảnh chụp vật liệu của người dùng.

## Ánh sáng
- `CoronaSun` + `CoronaSky`. Điểm bắt đầu khi chưa chỉnh phơi sáng: cường độ nắng và trời 0.05–0.09; đèn tấm trần (`CoronaLightMtl`) 2.5–4. Luôn render thử nhỏ rồi chỉnh.

## Camera
- Giữ camera và target cùng cao độ để cạnh đứng không đổ.
- Ngoại thất: fov 35–45; nội thất: fov 70–85, cao 1300–1600.

## Render
1. Thử nhỏ (~600 px, 8–20 pass), xem ảnh, chỉnh.
2. Ảnh chính 1400–2000 px, 40–80 pass. Max đứng trong lúc render: báo người dùng trước.
3. **Xuất .jpg.** PNG của Corona kèm nền trong suốt, trời sẽ hiện trắng.
4. Không ghi đè ảnh cũ: thêm `v2`, `v3`.

## Rà ảnh trước khi giao
Cháy sáng / bệt tối; vân lặp hoặc có đường nối; sai chiều vân; vật lơ lửng, xuyên nhau; nền ngoài trống; nhiễu hạt. Thấy lỗi thì nói rõ, không báo "đạt" khi chưa nhìn ảnh.
