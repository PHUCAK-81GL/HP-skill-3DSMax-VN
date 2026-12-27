---
name: hp-max-quy-uoc
description: Quy ước nền khi Claude làm việc với 3ds Max qua MCP hp-3dsmax — kiểm tra kết nối, khảo sát cảnh, đơn vị mm, đặt tên, layer, sao lưu, quyền hạn. Dùng TRƯỚC mọi thao tác 3ds Max, khi người dùng nói "mở 3ds Max", "kết nối Max", "Claude không thấy Max", "khảo sát file .max", hoặc khi skill hp-max-* khác yêu cầu.
---

# Quy ước 3ds Max

## 1. Kết nối
1. Gọi `max_ping`. Lỗi kết nối: nhờ người dùng mở 3ds Max rồi `Scripting > Run Script` chọn `C:\HP-MCP-3DSMax\max\hp_max_start.py` (bình thường tự bật khi mở Max). F11 xem dòng `HP MCP: da bat ket noi`.
2. Thiếu công cụ `max_*`: mở phiên Claude mới.
3. Chỉ làm trên Max đang mở khi người dùng cho phép trong phiên. Không điều khiển chuột, bàn phím.

## 2. Khảo sát trước khi làm
- `max_scene_info`: đơn vị hệ thống, số đối tượng, layer, bộ render, có thay đổi chưa lưu không.
- Cảnh có sẵn đối tượng của người dùng: không xóa, không dời. Cần tránh thì ẩn và báo lại.
- Trước khi sửa lớn: `max_save_copy` vào `_backup/YYMMDD/`.

## 3. Đơn vị, tên, layer
- Công cụ `max_create_*`, `max_transform`, `max_measure` nhận **mm**, tự quy đổi. Không đổi đơn vị hệ thống của file.
- `max_run_python` / `max_run_maxscript` dùng đơn vị hệ thống: quy đổi bằng `rt.units.decodeValue('1mm')`.
- Gốc: X = bề ngang, Y = chiều sâu (mặt tiền ở Y = 0, nhìn về +Y), Z = cao độ.
- Tên không dấu, có số: `Tuong_T1_01`, `Cua_Chinh_khung_01`.
- Layer: `KT_Tuong`, `KT_San`, `KT_Cua`, `KT_MatTien`, `NT_PhongKhach`, `NT_PhongAn`, `NT_Bep`, `NT_CauThang`, `HT_SanVuon`, `HT_CayXanh`, `AS_DenCamera`.

## 4. An toàn
- Hỏi trước khi xóa (`max_delete` bắt buộc `confirmed=true` sau khi người dùng đồng ý). Đối tượng thử do Claude vừa tạo thì được dọn.
- Không ghi đè file `.max`. Lưu bản mới `YYMMDD - Tên dự án - Địa chỉ.max`.
- Thư mục dự án: `01-Ho so dau vao`, `02-Mo hinh 3D` (kèm `map/`), `03-Anh render`, `_backup`.
- Thiếu kích thước, cao độ, vật liệu: hỏi, không tự đoán. Nếu người dùng bảo tự quyết thì ghi rõ là số giả định.

## 5. Giới hạn đã biết
- `3dsmaxbatch.exe` (chạy ngầm) cần bản quyền hợp lệ; không lấy được thì chỉ làm trên Max đang mở. Không tìm cách lách bản quyền.
- Ảnh `max_screenshot` đôi khi là khung hình cũ: kiểm chứng bằng số đo và render.
- Mới thử trên 3ds Max 2022 + Corona.
