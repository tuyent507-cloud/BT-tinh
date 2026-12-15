# Máy tính thông minh – PWA

## Có trong gói
- Máy tính thường và máy tính khoa học: sin/cos/tan, hàm lượng giác ngược, log/ln, căn bậc hai/căn bậc ba, giai thừa, phần trăm, π, e, lũy thừa.
- Biểu thức có ngoặc và phép nhân ngầm, ví dụ `5(2+3)^2`.
- Kết quả dự kiến tự cập nhật; bấm `=` hoặc nói “bằng” / “kết quả” để chốt.
- Giọng đọc có thể bật/tắt trong Cài đặt; chế độ micro giữ trạng thái nghe và tự khởi động lại sau khi đọc kết quả nếu trình duyệt cho phép.
- Lịch sử, cài đặt lưu trên thiết bị, cài PWA, cửa sổ thu nhỏ kéo và đổi kích thước bên trong trang ứng dụng.

## Cài lên GitHub Pages
1. Giải nén ZIP.
2. Tải toàn bộ nội dung bên trong thư mục `smartcalc` lên thư mục gốc của repository GitHub Pages (giữ nguyên thư mục `icons`).
3. Bật GitHub Pages cho nhánh/thư mục đang dùng và chờ deploy hoàn tất.
4. Mở website bằng Chrome Android, cấp quyền micro khi dùng giọng nói. Khi Chrome hiện “Cài đặt ứng dụng” thì chọn cài ứng dụng; không chọn tạo lối tắt.

## Chạy thử cục bộ
Service Worker và cài PWA cần chạy qua HTTPS hoặc localhost. Mở thư mục bằng một máy chủ tĩnh, ví dụ `python -m http.server 8000`, sau đó truy cập `http://localhost:8000`.

## Giới hạn cần biết
- Nhận dạng giọng nói tiếng Việt dùng Web Speech API của trình duyệt; khả năng nhận dạng và nghe liên tục phụ thuộc Chrome, Android, kết nối mạng và quyền micro. PWA không thể đảm bảo nghe khi bị đưa xuống nền hoặc khi màn hình khóa.
- Cửa sổ thu nhỏ chỉ di chuyển/đổi kích thước bên trong giao diện PWA. Muốn cửa sổ nổi đè lên ứng dụng khác cần một ứng dụng Android native với quyền hiển thị trên ứng dụng khác.
- Lựa chọn giọng nam/nữ chỉ là ưu tiên tên giọng mà hệ thống cung cấp; không thể đảm bảo thiết bị nào cũng có đủ hai giới giọng.
- ZIP này là bản PWA dựng mới theo đặc tả đã thống nhất; không phải commit trực tiếp vào repository GitHub của bạn. Hãy sao lưu website hiện tại trước khi thay tệp.
