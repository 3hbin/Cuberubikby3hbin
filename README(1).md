# Rubik Studio — Giải, học và mô phỏng Rubik 3D

Web Rubik chạy thẳng trên trình duyệt, **không cần cài đặt**, toàn bộ nằm trong một file `index.html`.
Hỗ trợ tô màu khối, nhận lời giải từng bước kèm mô hình 3D, học công thức và luyện tập ngay trên điện thoại lẫn máy tính.

**🔗 Demo trực tiếp:** https://3hbin.github.io/Cuberubikby3hbin/

<img src="https://github.com/user-attachments/assets/423ee4bf-8434-47a0-b50b-5dd6ccc6ecab" alt="Rubik Studio — banner giới thiệu" width="900">

## Giao diện

| Máy tính | Điện thoại |
| --- | --- |
| <img src="https://github.com/user-attachments/assets/5a742ab2-1102-42e6-89d6-db6b520e07ce" alt="Giao diện trên máy tính" width="360"> | <img src="https://github.com/user-attachments/assets/a624677a-f323-4ea8-817c-fb840f610ef3" alt="Giao diện trên điện thoại" width="170"> |

---

## 1. Tính năng chính

### Tab “Giải Rubik”
- Chọn kích thước **2×2, 3×3, 4×4 … 9×9**; bộ sinh lời giải chuẩn cho **2×2 và 3×3**, các kích thước lớn dùng để tô màu, xoay và luyện tập.
- Tô màu 6 mặt theo lưới phẳng, hoặc mở **trình sửa từng mặt** (phóng to, hoàn tác, tô ô trống, chọn ảnh/chụp từng mặt).
- **Quét màu bằng camera**, hoặc chọn ảnh có sẵn trong máy.
- Nút **“Tạo cube xáo thử”** để có khối ngẫu nhiên; **“Xoá hết”** để làm mới.
- Nhập sẵn **chuỗi nước xoay** (ví dụ `R U R' U'`) rồi áp dụng.
- Bấm **“Giải!”**: hiệu ứng **loading xoay** (màn hình làm mờ) trong lúc kiểm tra màu và tính lời giải, tự tắt khi xong.
  - Mô hình 3D xoay từng nước, kèm hướng dẫn chữ cho từng bước.
  - Điều khiển: **Lùi · Nước tiếp · Tự chạy · Về đầu**, chọn tốc độ xoay, thanh tua tới bước bất kỳ.
  - **Đọc to từng nước bằng tiếng Việt** (nút bật/tắt “Đọc to”), kèm rung nhẹ trên điện thoại.
  - Nút **“Chép link chia sẻ cube này”**: gửi đúng trạng thái khối cho bạn bè qua đường link.
- Kiểm tra màu 3D (**Xem màu 3D**): xoay góc nhìn, phóng to, chọn mặt, cảnh báo ô thừa màu/góc sai; khối đủ màu sẽ tự mở xem.
- Báo lỗi rõ ràng: ô sai được viền đỏ; góc bị vặn tại chỗ sẽ báo không giải được.

### Tab “Xoay 3D”
- Tự do xoay khối: chọn **mặt (U/R/F/D/L/B)** và **lớp xoay**, chiều thuận/ngược/nửa vòng.
- Nhập chuỗi nước xoay tùy ý; hỗ trợ cả các **hình khối (shape)** và chế độ nhập màu để tìm lời giải.
- Kéo để xoay góc nhìn, cuộn chuột (máy tính) để phóng to.

### Tab “Học Rubik”
- Lộ trình 4 bước trực quan ở đầu tab; mỗi bước có ô **🎯 Mục tiêu**, ô **💡 Mẹo** và hình minh hoạ.
- Bài học cho **2×2 và 3×3** theo phương pháp **từng lớp (layer-by-layer)**.
- Hình minh hoạ từng bước, danh sách công thức, nút **“Xem 3D”** chạy thử từng công thức.
- Cuối mỗi khoá có **bảng tổng hợp công thức** (3×3: 7 công thức; 2×2: 3 động tác) để ôn dần.
- Bài học **4×4 → 9×9** theo phương pháp **khử về 3×3**: nhận diện mảnh → ghép tâm → ghép cạnh → giải như 3×3; kèm thống kê số mảnh, mức độ khó và mẹo lỗi chẵn lẻ.
- Hướng dẫn có hình cho **Pyraminx, Megaminx, Skewb**, kèm nút mở mô phỏng 3D để xoay thử.

### Tab “Luyện tập”
- **Xáo khối** và **gợi ý nước tiếp theo**.
- **Đua bấm giờ**: bắt đầu/dừng/xáo mới, thanh so sánh với thành tích.
- **Ghi lại thao tác** rồi phát lại, tạm dừng, bước từng nước, tua vị trí.
- Tìm nước tiếp theo, tập theo bài hướng dẫn, **câu hỏi trắc nghiệm**, và bảng **thống kê** kết quả.

### Tiện ích chung
- **Đồng hồ bấm giờ** lưu 50 lần gần nhất; thống kê kết quả tập luyện (lưu trên máy bằng localStorage).
- Giao diện **sáng/tối**, đổi **bề mặt khối** (Bóng / Mờ / Viền rõ) và **bảng màu** (Cổ điển / Pastel / Tương phản).
- Bật/tắt **âm thanh khi xoay**; phím tắt: `→` nước tiếp, `←` lùi, `Space` tự chạy, `Home` về đầu.
- Favicon khối Rubik trên tab trình duyệt; hiệu ứng chuyển động nhẹ, tự tắt với trình duyệt bật giảm chuyển động.
- **Giao diện dịp lễ**: tự đổi tông màu hero/nút và thêm hiệu ứng bay (hoa vàng, tuyết, tim, sao…) vào Tết Nguyên Đán, Giáng sinh, Halloween, Valentine và Quốc khánh 2/9.
- Responsive: một cột trên điện thoại, hai cột trên màn hình rộng.

---

## 2. Yêu cầu sử dụng

- Trình duyệt hiện đại: Chrome, Edge, Firefox, Safari (bản mới).
- Không cần server, không cần cài thư viện.
- **Camera chỉ mở trực tiếp khi trang chạy HTTPS.** Trên HTTP, nút quét vẫn dùng được bằng cách chọn ảnh có sẵn trong máy.

## 3. Cách dùng nhanh

1. Mở file `index.html` bằng trình duyệt, hoặc mở link demo ở trên.
2. Chọn tab **Giải Rubik**, chọn kích thước khối.
3. Tô màu từng mặt (hoặc bấm **Tạo cube xáo thử**, hoặc quét bằng camera).
4. Bấm **Giải!** và làm theo từng nước hiển thị trên mô hình 3D.
5. Muốn học: sang tab **Học Rubik**; muốn rèn tay: tab **Luyện tập**.

## 4. Quy ước ký hiệu các nước xoay

| Mặt | Ký hiệu |
| --- | --- |
| Trên (Up) | `U` |
| Dưới (Down) | `D` |
| Trước (Front) | `F` |
| Phải (Right) | `R` |
| Trái (Left) | `L` |
| Sau (Back) | `B` |

- Ký hiệu không dấu: xoay **thuận chiều kim đồng hồ** 90°.
- `'` (ví dụ `R'`): xoay **ngược chiều kim đồng hồ** 90°.
- `2` (ví dụ `R2`): xoay **nửa vòng** 180°.

## 5. Cấu trúc mã nguồn

- `index.html`: toàn bộ HTML + CSS + JavaScript trong một file duy nhất (vanilla JS, không framework).
- Thư viện giải khối 3×3 **cubejs** được bundle sẵn trong file.
- Phông chữ **Be Vietnam Pro** tải từ Google Fonts; có fallback hệ thống nếu offline.
- Hình minh hoạ trong README được lưu dưới dạng GitHub Assets (user-attachments).
- `README.md`: tài liệu này.

## 6. Chạy trên GitHub Pages

1. Đưa file lên repository, giữ `index.html` ở thư mục gốc.
2. Vào **Settings → Pages**.
3. Mục **Branch** chọn `main` và thư mục `/ (root)`, rồi **Save**.
4. Sau khoảng 1 phút truy cập được dạng: `https://<tên-tài-khoản>.github.io/<tên-repo>/`
   - Bản hiện tại: https://3hbin.github.io/Cuberubikby3hbin/

Chạy offline: chỉ cần mở thẳng `index.html` bằng trình duyệt (một số tính năng camera/chia sẻ link có thể hạn chế khi dùng `file://`).

## 7. Lưu ý kỹ thuật

- Khối nhập sai (ví dụ một góc có 2 ô cùng màu) sẽ bị báo lỗi và viền đỏ ô tương ứng.
- Khối có góc bị **vặn tại chỗ** (twisted corner) không thể giải bằng các nước xoay thông thường; web sẽ báo không giải được.
- Dữ liệu hẹn giờ, thống kê và tuỳ chỉnh giao diện được lưu cục bộ bằng `localStorage` trên trình duyệt đang dùng.
- Trang tĩnh không thể khoá tuyệt đối mã nguồn phía client; các thao tác chặn sao chép nhanh chỉ mang tính hỗ trợ.

## 8. Tuỳ chỉnh nhanh

- **Màu chủ đề / giao diện sáng-tối:** khu vực cài đặt ở cuối tab Giải Rubik.
- **Bề mặt và bảng màu khối:** mục tuỳ chỉnh trong tab Luyện tập.
- **Giọng đọc và tốc độ:** nút “Đọc to” và ô chọn tốc độ xoay.

## 9. Công nghệ

HTML, CSS, JavaScript thuần · cubejs (bundle sẵn trong file) · localStorage · Web Speech API (đọc tiếng Việt) · MediaDevices (camera) · `llms.txt` tóm tắt nội dung cho công cụ đọc web. Toàn bộ không phụ thuộc tài khoản dịch vụ bên ngoài.

---

© 2026 Rubik Studio · Bản quyền thuộc về 3hbin — cấm sao chép làm trang giả.

Liên hệ: vn797077@gmail.com · vn812013@gmail.com

Discord cộng đồng: https://discord.gg/ANn67Mqff
