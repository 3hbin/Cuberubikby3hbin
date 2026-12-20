# Giải Rubik 2x2 và 3x3

Web giải Rubik 2x2 và 3x3 chạy ngay trên trình duyệt, không cần cài đặt. Toàn bộ nằm trong một file `index.html`.

Mã nguồn: https://github.com/3hbin/Cuberubikby3hbin

## Tính năng

- **Giải cube:** tô màu 6 mặt bằng tay, bấm "Tạo cube xáo thử" để có cube ngẫu nhiên, hoặc quét màu bằng camera.
- **Lời giải 3D:** cube xoay từng nước, có hướng dẫn bằng chữ cho từng nước.
- **Điều khiển:** Nước tiếp, Lùi, Tự chạy, Về đầu, chọn tốc độ xoay.
- **Đọc to:** đọc từng nước bằng tiếng Việt, hợp để vừa nghe vừa xoay cube thật.
- **Chia sẻ:** bấm "Chép link chia sẻ cube này" để gửi cube đã giải cho bạn bè.
- **Học Rubik:** hướng dẫn từng bước theo phương pháp từng lớp, có hình minh hoạ và nút "Xem 3D" chạy thử từng công thức. Có cả bài cho 2x2 và 3x3.
- **Đồng hồ bấm giờ** và giao diện sáng/tối.
- **Trên máy tính:** giao diện hai cột, cuộn chuột để phóng to, phím tắt (→ nước tiếp, ← lùi, Space tự chạy, Home về đầu).

## Cách dùng

1. Mở file `index.html` bằng trình duyệt, hoặc mở trang đã đưa lên GitHub Pages.
2. Chọn **Rubik 2x2** hoặc **Rubik 3x3**.
3. Tô màu từng mặt, hoặc bấm **Quét màu bằng camera**.
4. Bấm **Giải!**, rồi làm theo từng nước.

Quy ước mặt: **U** trên, **D** dưới, **F** trước, **R** phải, **L** trái, **B** sau. Chữ `'` là xoay ngược chiều kim đồng hồ, `2` là xoay nửa vòng.

## Chạy trên GitHub Pages

1. Vào Settings → Pages.
2. Ở mục Branch chọn `main` và thư mục `/ (root)`, rồi Save.
3. Sau khoảng một phút sẽ có link dạng `https://<tên>.github.io/Cuberubikby3hbin/`.

## Lưu ý

- **Camera** chỉ mở trực tiếp khi trang chạy HTTPS. Trên HTTP, nút quét vẫn dùng được bằng cách chọn ảnh có sẵn trong máy.
- Cube nhập sai (ví dụ có góc mang 2 ô cùng màu) sẽ bị báo lỗi và các ô của góc đó được viền đỏ.
- Cube có góc bị vặn tại chỗ không giải được bằng các nước xoay thông thường. Web sẽ báo không giải được.

## Công nghệ

HTML, CSS và JavaScript thuần. Thư viện giải 3x3 là [cubejs](https://github.com/ldez/cubejs), bundle sẵn trong file. Phông chữ lấy từ Google Fonts.
