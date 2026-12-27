---
name: hp-max-dung-kien-truc
description: Dựng kiến trúc nhà phố / nhà ở trong 3ds Max qua MCP hp-3dsmax — tường có ô cửa, sàn, trần, mái, cột, cửa nhôm kính, mặt tiền, cầu thang, ban công, từ bản vẽ DWG, ảnh phác hoặc lời mô tả. Dùng khi người dùng nói "dựng nhà trong 3ds Max", "dựng mặt tiền", "dựng tường trong Max", "dựng ngoại thất".
---

# Dựng kiến trúc

Đọc `hp-max-quy-uoc` trước.

## 1. Chốt thông số
Lập bảng và cho người dùng duyệt: rộng × sâu, số tầng, chiều cao từng tầng, dày sàn, dày tường, vị trí và kích thước cửa (rộng, cao, bệ), ban công, mái, cầu thang.
Có DWG: nhập bằng `rt.importFile(path, rt.Name('noPrompt'))` trên cảnh làm việc, kiểm tra đơn vị bằng cách đo một cạnh đã biết (phần này **cần kiểm tra** trên file thật, không sửa file DWG gốc).

## 2. Thứ tự dựng
1. Nền, sân, vỉa hè.
2. Sàn, mái: `max_extrude_polygon` (lỗ thang là `holes`).
3. Tường: `max_create_wall` — `start`/`end` là tim tường, `openings` = `[{offset, width, sill, height}]`. Góc tường: tính điểm đầu cuối để không chồng, không hở.
4. Cửa: khung + đố + kính bằng `max_create_box` (khung 60 × 80, kính 10 là số gợi ý).
5. Mặt tiền: dầm, trụ ốp, lam (`max_clone_array`), lan can.
6. Cầu thang.

Dựng nhiều thì viết script Python gọi `hp_tools` (xem `examples/nha_pho_mau.py` trong repo MCP), chạy bằng `max_run_python`.

## 3. Yêu cầu kỹ thuật bắt buộc rà
Trị số theo tiêu chuẩn phải **kiểm tra lại văn bản hiện hành** trước khi đưa vào hồ sơ.
- Cầu thang: chiều cao bậc đều; 2h + b khoảng 600–640 mm; thông thủy đầu người trên mọi bậc; mép lỗ sàn khớp bậc trên cùng, không để khe hở; có tay vịn liên tục; có dầm/bản thang đỡ bậc.
- Quanh lỗ thang tầng trên, ban công, sân thượng: có lan can, đủ chiều cao tính từ mặt sàn hoàn thiện.
- Cửa không đâm vào dầm, sàn; cửa sổ không bị tủ che.
- Nhà ở: đủ vệ sinh, cột/dầm hợp lý nếu dùng cho thiết kế thật.

## 4. Kiểm chứng
`max_check_model` (lưới hở, scale, trùng khít), `max_measure` / `max_object_info` cho các kích thước chính, so với bảng thông số. Báo rõ phần chưa kiểm tra.

## Giới hạn
Chưa có công cụ riêng cho tường cong, mái dốc. Mô hình và ảnh 3ds Max **không thay bản vẽ kỹ thuật 2D** (mặt bằng, mặt đứng, mặt cắt có kích thước): phần đó làm bằng AutoCAD/Revit.
