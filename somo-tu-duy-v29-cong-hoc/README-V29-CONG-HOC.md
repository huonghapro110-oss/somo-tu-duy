# SoMo Tư Duy V29 – Cổng học: học vài flashcard rồi mới vào app (tham khảo WordBit)

## Giới hạn quan trọng (nói trước)
WordBit là **app Android gốc** nên được vẽ đè lên màn hình khóa mỗi lần mở máy. SoMo là **web app** nên **không thể** hiện trên màn hình khóa hay chặn việc mở khóa điện thoại. Cổng học này hiện **ngay khi bạn mở SoMo**, đầy màn hình, và chỉ cho vào sau khi học xong số thẻ đã đặt.

## Cách bật
Menu → **🚪 Cổng học khi mở app** (ngay dưới “Ôn tập thông minh”). Mặc định **TẮT** để không chặn bạn bất ngờ.
- **Số thẻ mỗi lần**: 3 đến 10 (mặc định 5).
- **Khi nào hiện**: mỗi lần mở app (rời app ≥ 1 phút) / sau khi rời app ≥ 15 phút / mỗi ngày 1 lần.
- **Nguồn thẻ**: sơ đồ đang mở, hoặc **tất cả sơ đồ** (sơ đồ đặt mật khẩu bị bỏ qua).
- **Bỏ qua**: cho phép (giữ nút 5 giây) hoặc **nghiêm** (không có nút bỏ qua).
- **▶ Học thử ngay** để xem trước.

## Màn hình học
- Chọn thẻ theo thứ tự ưu tiên: **thẻ đang sai → thẻ quá hạn → thẻ mới**; thẻ chưa đến hạn không bị lấy.
- Chạm thẻ hoặc Space để xem đáp án; chấm **Quên / Khó / Nhớ / Dễ** (phím 1–4; vuốt phải = Nhớ, vuốt trái = Quên). Quên thì thẻ quay lại cuối buổi một lần. Hỗ trợ cả thẻ tự đặt (`Câu hỏi :: đáp án`, `{{điền trống}}`).
- Nút 🔊 đọc to thẻ.
- Xong: hiện kết quả và **chuỗi ngày học liên tiếp** rồi vào app.
- Kết quả chấm được lưu vào tiến độ học như bình thường (đồng bộ đám mây theo từng thẻ). Thẻ của sơ đồ khác cũng được lưu vào tiến độ riêng của sơ đồ đó.
- Khi cổng mở, phím tắt của sơ đồ phía sau (Delete, Backspace…) bị chặn, tránh xóa nhầm.
- Bỏ qua **không** tính là đã học, nhưng sẽ không hỏi lại ngay trong 2 phút. Chưa có thẻ nào thì không chặn bạn.
- Vừa quay về từ đăng nhập Google thì không chặn.

## Muốn ép học ngay sau khi mở khóa điện thoại
- **Lối tắt**: nhấn giữ biểu tượng SoMo trên màn hình chính → “Học flashcard” (tùy máy; có thể cần cài lại app để nhận lối tắt).
- **Địa chỉ trực tiếp**: `…/index.html?hoc=1` luôn mở thẳng cổng học (kể cả khi cài đặt đang tắt). Dùng app tự động hóa (MacroDroid, Tasker…) tạo quy tắc “khi mở khóa màn hình → mở địa chỉ này”. Địa chỉ đầy đủ có sẵn trong bảng cài đặt, có nút Sao chép.
Cách này mở SoMo ngay sau khi mở khóa chứ không chặn trước khi mở khóa.

## Cập nhật
Upload ghi đè `index.html`, `sw.js`, `manifest.json` và README → Commit → đợi Pages → đóng hẳn app, mở lại. Cuối bảng ☁ phải ghi “Phiên bản app: V29”.
