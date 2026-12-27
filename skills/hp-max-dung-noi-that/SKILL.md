---
name: hp-max-dung-noi-that
description: Dựng nội thất trong 3ds Max qua MCP hp-3dsmax — sofa, bàn ghế, tủ bếp, vách tivi, giường, rèm, đèn, cây trang trí theo ảnh mẫu và kích thước. Dùng khi người dùng nói "dựng nội thất 3ds Max", "bày phòng khách", "dựng sofa / tủ bếp trong Max".
---

# Dựng nội thất

Đọc `hp-max-quy-uoc` trước.

## Chốt thông số
Kích thước phòng, danh sách đồ, kích thước từng món, phong cách, bảng màu. Có ảnh mẫu thì liệt kê món nhìn thấy để người dùng xác nhận.

## Cách dựng
- Đồ gỗ, tủ: `max_create_box`; cánh tủ tách khối, chừa khe 3 mm.
- Nệm, gối, mặt bàn bo: `ChamferBox` qua `max_run_python` (fillet 20–90 mm, 4 phân đoạn).
- Rèm: đa giác lượn sóng rồi `max_extrude_polygon`.
- Cây: tán lá là nhiều mặt lá nhỏ (xem `examples/vat_lieu_v2.py`), không dùng khối cầu trơn.
- Đồ lặp: `max_clone_array` (instance).
- Đồ phức tạp (ghế mẫu, thiết bị): đề nghị lấy từ thư viện Chaos Cosmos hoặc thư viện của người dùng, ghép bằng `rt.mergeMaxFile`. Không tải đồ từ nguồn không rõ bản quyền.

## Rà thẩm mỹ và công thái học
- Lối đi chính nên từ 600 mm; đồ không xuyên tường, không chồng nhau, không lơ lửng.
- Tỷ lệ thực: ghế ngồi cao ~450, bàn ăn ~750, bếp ~860, tivi tâm ~1100–1300 (số tham khảo).
- Không chắn cửa, cầu thang, cửa sổ.
- Màu: 1 màu nền, 1 vật liệu chính, 1 màu nhấn.

## Kiểm chứng
`max_check_model`, `max_measure` giữa các món lớn, render thử rồi nhìn ảnh trước khi báo xong.
