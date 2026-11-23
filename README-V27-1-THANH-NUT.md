# SoMo Tư Duy V27.1 – Cột nút bên phải không bị "trôi"

## Nguyên nhân (hai chỗ)
1. **Vùng sơ đồ bị trình duyệt cuộn ngầm.** Cột nút nằm bên trong vùng sơ đồ. Khi thêm nhánh/sửa chữ, trình duyệt có thể tự cuộn vùng đó để "thấy" ô đang gõ, kéo theo cả cột nút lệch đi dù giao diện đã ẩn thanh cuộn.
2. **Cột nút quá cao so với màn hình thấp.** V26 thêm 3 nút (🔗 ✂ 📌) và cho cột tự cuộn bên trong khi hết chỗ, nên chạm/kéo trúng thì các nút trượt đi.

## Đã sửa
- Vùng sơ đồ dùng `overflow: clip` và tự trả về vị trí 0 nếu có bất kỳ cuộn nào xảy ra (cả vùng bao ngoài và trang).
- Khi thêm nhánh hoặc sửa chữ trực tiếp, ô nhập được focus với `preventScroll` (không cuộn vùng sơ đồ).
- Cột nút không còn tự cuộn. Thiếu chỗ thì **tự xếp thành nhiều cột** (hoặc nhiều hàng khi xoay ngang), cột đầu luôn sát mép phải; tự tính lại khi xoay màn hình, đổi cỡ cửa sổ, thu/mở bảng điều khiển.

## Cập nhật
Upload ghi đè `index.html`, `sw.js` và README → Commit → đợi Pages → đóng hẳn app, mở lại. Cuối bảng ☁ phải ghi “Phiên bản app: V27.1”.
Nếu vẫn thấy cột nút trôi, hãy cho biết đang làm thao tác gì ngay trước đó (thêm nhánh, sửa chữ, thu bảng điều khiển, xoay màn hình…) và trên thiết bị nào.
