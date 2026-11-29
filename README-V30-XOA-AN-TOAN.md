# SoMo Tư Duy V30 – Xóa nút phải hỏi lại, nhánh lớn hỏi thêm lần nữa, có Thùng rác

## Quy tắc khi xóa nút (nút “Xóa nút”, phím Delete/Backspace, menu nhấn giữ, “Xóa các nút đã chọn”)
1. **Nút “Ý mới” mặc định, trống** (chưa có ghi chú, ảnh, liên kết, tệp… và không có nút con có nội dung): xóa ngay, không hỏi.
2. **Mọi nút khác**: hiện hộp “Xóa nút này?” nêu tên nút và số nút con sẽ bị xóa theo. Mặc định đứng ở **Hủy**; Esc hoặc chạm ra ngoài = hủy.
3. **Nút có từ 3 nút con trở lên (cộng dồn mọi cấp)**, hoặc chọn nhiều từ 3 nút nội dung trở lên: **hỏi thêm lần thứ hai** “⚠ Xóa cả nhánh N nút?”, liệt kê nội dung bên trong, nút xóa bị **khóa 1,5 giây** (đếm ngược) để không bấm đúp lỡ tay. Đồng thời app tự lưu một **phiên bản** (“Trước khi xóa …”) trong Lịch sử phiên bản.
4. Nút gốc và nút đang cố định 📌 vẫn không xóa được.
5. Bấm Delete liên tục cũng chỉ mở một hộp hỏi.

## Thùng rác (cứu cả khi đã thoát app)
- Nhánh bị xóa (nút, các nút con, dây quan hệ liên quan) được cất vào **Menu → 🗑 Thùng rác**, giữ **30 ngày**, tối đa **20 lần xóa**.
- **↩ Khôi phục** đưa về đúng nút cha cũ (nút cha đã mất thì gắn vào nút gốc), nút con và dây quan hệ được nối lại. Nút được đánh số mới nên không đè lên nút khác.
- Thùng rác nằm **trong dữ liệu sơ đồ**: đóng app, mở lại vẫn còn và đồng bộ đám mây cùng sơ đồ. Bấm ↶ hoàn tác thì mục tương ứng tự ẩn khỏi thùng rác.
- “✕ Xóa hẳn” và “Dọn sạch” cũng phải xác nhận.
- Nút “Ý mới” trống bị xóa không vào thùng rác.

## Lưới an toàn khác
Trước khi **thay cả sơ đồ** bằng dàn ý, “Tạo từ mẫu” hoặc nhập file, app tự lưu một phiên bản (Menu → Lịch sử phiên bản).

## Lưu ý
- Xóa **cả sơ đồ** khỏi thư viện vẫn là thao tác riêng (đã có sẵn 2 lần bấm “Chắc chắn?”) và thùng rác đi theo sơ đồ nên cũng mất.
- Thùng rác chứa cả ảnh của nút đã xóa nên làm dữ liệu sơ đồ nặng hơn (giới hạn khoảng 3 MB).

## Cập nhật
Upload ghi đè `index.html`, `sw.js` và README → Commit → đợi Pages → đóng hẳn app, mở lại. Cuối bảng ☁ phải ghi “Phiên bản app: V30”.
