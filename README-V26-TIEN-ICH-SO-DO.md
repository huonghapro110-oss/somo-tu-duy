# SoMo Tư Duy V26 – Xuống dòng, dán ảnh, nối/tháo dây, cố định khung, thứ tự trình chiếu

## 1. Xuống dòng trong nút
- Ô “Nội dung nút” giờ là ô nhiều dòng: **Enter = xuống dòng** (điện thoại cũng vậy).
- Sửa chữ trực tiếp trên sơ đồ: **Enter = xong**, **Shift + Enter = xuống dòng**.
- Chữ xuống dòng hiển thị đúng trên sơ đồ, trong PNG/SVG/PDF xuất ra. Dàn ý/Markdown vẫn 1 dòng cho mỗi nút (xuống dòng đổi thành dấu cách) để không vỡ cấu trúc.
- Giọng nói: nói “xuống dòng” cũng chèn dòng mới.

## 2. Dán ảnh
- Chọn nút rồi **Ctrl + V** (hoặc dán trên điện thoại bằng nút **📋 Dán ảnh** ở mục Ảnh & Khung): nhận ảnh chụp màn hình (Win+Shift+S), ảnh copy từ Google/trang web, ảnh copy từ ứng dụng khác.
- Ảnh được thu nhỏ (cạnh dài tối đa 480 px) rồi gắn vào nút; nút tự thành “khung ảnh” nếu đang là dạng thường.
- Đang gõ chữ trong ô mà clipboard có chữ: vẫn dán chữ bình thường.
- Một số trang web chặn lấy ảnh trực tiếp: khi đó app báo, bạn chụp màn hình rồi dán là được.

## 3–4. Nối dây / Tháo dây ra ngoài cột nút
Cột nút bên phải có thêm 3 nút:
- **🔗 Nối dây**: chọn nút nguồn → bấm 🔗 → chạm nút đích. Bấm 🔗 lần nữa, chạm nền trống hoặc Esc để hủy. Loại dây/nhãn đổi ở Menu → Quan hệ (mặc định “Quan hệ”).
- **✂ Tháo dây**: hiện danh sách dây của nút đang chọn (nếu nút chưa có dây thì hiện tất cả), bấm **✂ Tháo** từng dây. Hoặc bấm **“Chạm vào dây trên sơ đồ để tháo”**: chạm thẳng vào dây (vùng chạm rộng, dễ trúng); bấm ✂ lần nữa để thoát.
- Chỉ tháo/nối **dây quan hệ**; đường cha–con của cây không bị cắt (tránh làm mất cấu trúc).

## 5. 📌 Cố định khung
- Chọn nút → **📌**: nút được cố định (có dấu 📌): không kéo được, không xóa được, **không đổi cỡ khung** (“Khung to/nhỏ hơn” bị chặn) và **không bị “xếp lại”** khi bố cục tự động chạy. Bấm 📌 lần nữa để bỏ.
- Trước đây là “Khóa” (🔒) nằm sâu trong menu; nay gom chung thành một tính năng “Cố định”.

## 6. Sắp xếp thứ tự trình chiếu
Menu → Trình chiếu và tập trung → **Sắp xếp thứ tự trình chiếu**:
- **▲ ▼** đổi chỗ từng nút; **bỏ tích** để bỏ qua nút khi chiếu.
- **👆 Chạm các nút theo thứ tự**: chạm lần lượt các nút trên sơ đồ theo thứ tự muốn chiếu (hiện số 1, 2, 3…), bấm **Xong**. Chỉ các nút đã chạm được chiếu, nút còn lại bị bỏ qua (bật lại trong danh sách).
- **↺ Về thứ tự cây** để khôi phục mặc định; **▶ Chiếu** chiếu ngay.
- Nút thêm về sau nằm cuối danh sách. Thứ tự lưu cùng sơ đồ, đồng bộ đám mây và có trong file xuất .json.

## Cập nhật
Upload ghi đè `index.html`, `sw.js` và README → Commit → đợi Pages → đóng hẳn app, mở lại trên từng máy. Cuối bảng ☁ phải ghi “Phiên bản app: V26”.
