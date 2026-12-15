# Báo cáo kiểm tra trước bàn giao

## Đã kiểm tra bằng chương trình
- `node --check app.js`: đạt.
- `node --check sw.js`: đạt.
- `node tests/test-core.cjs`: đạt 14 ca kiểm tra lõi.
- Biểu thức `5(2+3)^2` và `12(2+3)^2`.
- Hàm sin/cos/tan ở DEG; log/ln; căn bậc hai/căn bậc ba; giai thừa; lũy thừa.
- Nhận dạng câu “năm cộng năm” và “ba tỷ chia cho một nghìn bảy trăm sáu mươi bảy”.
- Đọc số `1.697.793` đúng thành “một triệu sáu trăm chín mươi bảy nghìn bảy trăm chín mươi ba”.
- Manifest là JSON hợp lệ; HTML không có ID trùng; ba biểu tượng PNG đúng định dạng.
- ZIP đã được kiểm tra cấu trúc và không có lỗi nén.

## Chưa thể xác nhận trên thiết bị người dùng
- Chưa thử quyền micro, độ chính xác nhận dạng giọng nói thực tế và giọng TTS trên Oppo Find X8.
- Chưa thử lời mời cài đặt PWA trên Chrome Android thực tế.
- Chưa thử hành vi khi Android đưa Chrome xuống nền/khóa màn hình.
- Chưa thử nghiệm tương tác giao diện trên điện thoại thật.
- Chưa phải cửa sổ nổi Android toàn hệ thống; cửa sổ mini chỉ hoạt động bên trong trang PWA.

Kết quả kiểm tra mã không thay thế cho thử nghiệm trên điện thoại thật. Vui lòng giữ bản website hiện tại làm bản sao lưu trước khi thay thế.
