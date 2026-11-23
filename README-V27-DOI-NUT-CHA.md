# SoMo Tư Duy V27 – Tháo dây cha–con và gắn lại (không phải xóa làm lại)

## Vấn đề
Nút nối nhầm vào nút cha sai. Trước đây chỉ có cách xóa rồi viết lại. V26 mới tháo được **dây quan hệ** (dây phụ), chưa xử lý đường cha–con.

## Cách làm (giữ nguyên nội dung, màu và toàn bộ nhánh con)
1. Chạm chọn nút bị nối sai.
2. Bấm **✂** ở cột nút bên phải → mục “Dây cha–con” cho biết nút đang gắn vào nút cha nào.
3. Bấm **🔁 Tháo và gắn vào nút cha khác** → nút được viền vàng đứt nét, thanh phía trên hiện hướng dẫn.
4. **Chạm nút cha mới.** Xong: cả nhánh (nút và các con cháu) dời sang cạnh nút cha mới.
- Chưa chạm nút cha mới thì chưa mất gì; **Hủy / chạm nền trống / Esc** để thoát, dây cũ giữ nguyên.
- **Tháo về nút gốc**: đưa nút (cùng nhánh con) về làm con trực tiếp của nút gốc, rồi gắn lại sau cũng được.
- Cách khác: nhấn giữ nút → **⛓ Đổi nút cha**.
- Bấm **↶** nếu gắn nhầm.

## Quy tắc an toàn
- Không gắn nút vào chính nó hoặc vào nhánh con của nó (tránh vòng lặp).
- Nút gốc không có nút cha nên không tháo được.
- Nút đang cố định 📌 không đổi nút cha được (bỏ cố định trước).
- Nút cha đang thu gọn sẽ tự mở ra.
- Dây quan hệ (🔗) và thứ tự trình chiếu không bị ảnh hưởng.

## Cập nhật
Upload ghi đè `index.html`, `sw.js` và README → Commit → đợi Pages → đóng hẳn app, mở lại. Cuối bảng ☁ phải ghi “Phiên bản app: V27”.
