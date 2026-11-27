# SoMo Tư Duy V28 – Đọc các ô đã chọn, đọc dưới nền

## Đọc các ô đã chọn (danh sách phát)
Mở **🔊 Đọc / 🎙 Ghi văn bản** → mục **🎯 Đọc các ô đã chọn**.
1. **👆 Chọn ô trên sơ đồ**: bảng đóng lại, chạm lần lượt các ô muốn nghe (ví dụ ô “Khái niệm” của từng mục). Ô hiện số 1, 2, 3… theo thứ tự chạm; chạm lại để bỏ. Bấm **✔ Xong**.
   - Thanh chọn có **＋ Cùng tên**: tự thêm mọi ô cùng tên với ô vừa chạm (không phân biệt hoa/thường, bỏ dấu hai chấm cuối). Vd chạm một ô “Khái niệm” → thêm hết các ô “Khái niệm” của các mục khác, theo thứ tự cây.
   - **＋ Cùng cấp**: thêm mọi ô cùng cấp với ô vừa chạm.
2. Danh sách hiện trong bảng: **▲ ▼** đổi thứ tự, **✕** bỏ một ô, **🗑 Xóa danh sách**. Danh sách lưu cùng sơ đồ và đồng bộ đám mây.
3. **▶ Phát danh sách**: đọc xong ô này mới sang ô kế. Có **⏮ Ô trước, ⏸ Tạm dừng / ⏵ Đọc tiếp, ⏭ Ô kế, ⏹ Dừng**. Ô đang đọc được viền xanh trên sơ đồ.

Tùy chọn:
- **Đọc kèm các nhánh con của ô** (mặc định BẬT): đọc ô và toàn bộ nhánh con của nó, hợp khi nội dung khái niệm nằm trong nhánh con của ô “Khái niệm”. Tắt đi thì chỉ đọc đúng chữ trong ô.
- **Đọc tên mục cha trước mỗi ô**: đọc “Mục A. Khái niệm…” để biết đang nghe mục nào.
- **Lặp lại danh sách**; **Nghỉ giữa các ô** (0,5–3 giây); tốc độ dùng thanh “Tốc độ đọc” có sẵn.
- Câu dài tự chia thành đoạn ≤180 ký tự để không bị cắt giữa chừng. Ô đã bị xóa khỏi sơ đồ được bỏ qua.

## Đọc dưới nền (cố gắng tối đa, phụ thuộc thiết bị)
Khi bấm Phát (và cả khi bấm “Đọc toàn bộ Minimap / Đọc mục đang chọn”):
- Phát một âm thanh im lặng và đăng ký **điều khiển màn hình khóa / thanh thông báo** (tên ô đang đọc, Pause/Play, ô kế, ô trước, Dừng) để trình duyệt giữ trang chạy khi chuyển app hoặc tắt màn hình.
- **Giữ màn hình sáng** (tùy chọn) nếu máy vẫn bị ngắt khi khóa màn hình.
- Nếu giọng đọc bị hệ thống ngắt ngầm: tự đọc lại đoạn dở khi mở lại app, và bộ theo dõi tự đọc lại nếu im lặng quá 5 giây.
- Âm thanh nền tự tắt khi đọc xong/dừng.

### Giới hạn cần biết
Giọng đọc là giọng có sẵn của trình duyệt. Trình duyệt **không bảo đảm** cho giọng đọc chạy khi khóa màn hình: iPhone thường vẫn dừng; một số máy Android cũng có thể dừng, nhất là khi tiết kiệm pin quá chặt. Cách thử: bấm Phát, tắt màn hình 1–2 phút rồi mở lại; trên Android hãy đặt Chrome ở chế độ pin “Không hạn chế”.
Nếu máy của bạn vẫn bị ngắt, giải pháp chắc chắn hơn là **giọng AI qua mạng** (tạo file âm thanh rồi phát, chạy nền ổn định) – cần API key và Internet.

## Cập nhật
Upload ghi đè `index.html`, `sw.js` và README → Commit → đợi Pages → đóng hẳn app, mở lại. Cuối bảng ☁ phải ghi “Phiên bản app: V28”.
