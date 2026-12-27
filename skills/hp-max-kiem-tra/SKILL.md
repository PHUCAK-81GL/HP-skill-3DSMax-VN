---
name: hp-max-kiem-tra
description: Kiểm tra mô hình 3ds Max trước khi giao hoặc render — lưới hở, scale chưa reset, đối tượng trùng, thiếu vật liệu, thiếu đường dẫn ảnh, va chạm, lỗi kỹ thuật kiến trúc. Dùng khi người dùng nói "kiểm tra mô hình Max", "rà lỗi", "check scene", "file nặng".
---

# Kiểm tra mô hình

Đọc `hp-max-quy-uoc` trước. Chỉ đọc và báo cáo; sửa hoặc xóa phải được đồng ý.

1. `max_scene_info`: đơn vị, số đối tượng, bộ render, khung bao có hợp lý không.
2. `max_check_model`: lưới hở, scale, đối tượng phẳng, trùng khít, thiếu vật liệu. Tấm lá, mặt phẳng cố ý sẽ bị báo "lưới hở": ghi chú, không coi là lỗi.
3. Ảnh thiếu đường dẫn: duyệt `rt.getClassInstances(rt.Bitmaptexture)`, kiểm `os.path.isfile(b.filename)`.
4. Va chạm: so khung bao các món đồ với nhau và với tường (`max_measure`; khe âm ở cả 3 trục là chồng lấn).
5. Kỹ thuật: rà theo mục 3 của `hp-max-dung-kien-truc`.
6. Báo cáo bảng: đối tượng, lỗi, mức độ, đề xuất sửa. Ghi rõ những mục chưa kiểm.
