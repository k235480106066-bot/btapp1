# Phần 1: Tìm Hiểu Về MIT App Inventor

## 1. MIT App Inventor là gì?
**MIT App Inventor** (<https://ai2.appinventor.mit.edu/>) là môi trường lập trình trực quan trên nền web giúp mọi người — kể cả người mới bắt đầu chưa biết Java hay Kotlin — có thể tự tạo ra các ứng dụng di động chạy thật trên hệ điều hành **Android** (và xem thử trên **iOS**).

Dự án ban đầu được Google phát triển (2010), sau đó chuyển giao cho **Viện Công nghệ Massachusetts (MIT)** tiếp tục duy trì, nâng cấp và cung cấp hoàn toàn miễn phí cho giáo dục và cộng đồng.

---

## 2. Tại sao nói MIT App Inventor rất dễ tiếp cận ("Easy")?

| Tiêu chí | Lập trình Android truyền thống (Android Studio / Kotlin) | MIT App Inventor |
| :--- | :--- | :--- |
| **Cài đặt môi trường** | Cần máy RAM 8–16GB, tải Android Studio, SDK, Gradle hàng GB | **Không cần cài gì** — mở trình duyệt Chrome/Edge là làm ngay |
| **Thiết kế giao diện** | Viết XML / Jetpack Compose | **Kéo – thả trực quan** thấy ngay trên màn hình điện thoại mẫu |
| **Viết logic xử lý** | Gõ code từng dòng, dễ sai cú pháp (`;`, `{}`, kiểu dữ liệu) | **Ghép khối lệnh (Blockly)** như xếp hình LEGO — sai kiểu là khối không ghép vào nhau được |
| **Chạy thử lên điện thoại** | Cắm cáp bật USB Debugging hoặc mở máy ảo nặng | **Quét 1 mã QR** bằng MIT AI2 Companion là chạy trực tiếp sau 3 giây |
| **Xuất file cài đặt `.apk`** | Cấu hình signing key, Gradle build | **1 cú nhấp chuột**: `Build → Android App (.apk)` |

---

## 3. Cấu trúc giao diện làm việc của MIT App Inventor

MIT App Inventor chia thành **2 chế độ làm việc** cực kỳ rõ ràng:

### 3.1. Chế độ `Designer` (Thiết kế giao diện)
Gồm 4 vùng từ trái sang phải:
1. **Palette (Bảng thành phần):** Chứa tất cả các linh kiện để kéo vào app, chia theo nhóm:
   - *User Interface:* `Button` (Nút bấm), `Label` (Nhãn chữ), `TextBox` (Ô nhập), `Image` (Ảnh), `Notifier` (Hộp thoại thông báo)...
   - *Layout:* `VerticalArrangement` (Sắp xếp dọc), `HorizontalArrangement` (Sắp xếp ngang), `TableArrangement`...
   - *Media, Sensors, Storage, Connectivity:* Camera, TextToSpeech, Cảm biến gia tốc, GPS, `TinyDB`, `Web`, Bluetooth...
2. **Viewer (Khung xem trước):** Màn hình điện thoại mô phỏng nơi bạn thả các thành phần vào.
3. **Components (Cây thành phần):** Hiển thị cấu trúc cha-con của tất cả linh kiện trên màn hình hiện tại, cho phép **Rename** (đổi tên dễ nhớ như `btnGiai`, `txtA`) hoặc **Delete**.
4. **Properties (Thuộc tính):** Tinh chỉnh chi tiết cho thành phần đang chọn: `Text`, `FontSize`, `FontBold`, `BackgroundColor`, `TextColor`, `Width` (`Fill parent` / `%`), `Shape` (`Rounded`)...

### 3.2. Chế độ `Blocks` (Lập trình khối lệnh)
Gồm 2 vùng chính:
1. **Blocks (Kho khối lệnh):**
   - *Built-in:* `Control` (điều kiện `if-else`, vòng lặp, `open another screen`, `close screen`), `Logic` (`and`, `or`, `not`), `Math` (cộng, trừ, nhân, chia, so sánh, làm tròn), `Text` (nối chuỗi `join`, cắt khoảng trắng `trim`, kiểm tra rỗng `is empty`), `Lists`, `Variables`, `Procedures`.
   - *Screen Components:* Các khối sự kiện (màu vàng nâu như `when Button.Click`), phương thức (màu tím), và đọc/ghi thuộc tính (màu xanh lá như `set Label.Text to ...`, `get TextBox.Text`).
2. **Viewer (Vùng ghép khối):** Kéo khối ra và lắp ghép thành luồng logic hoàn chỉnh. Phía góc dưới có biểu tượng **Thùng rác** để xóa khối thừa và **Ba lô (Backpack)** để copy khối giữa các màn hình.

---

## 4. Các định dạng tệp quan trọng trong MIT App Inventor

- **`.aia` (App Inventor Archive):** Tệp **mã nguồn dự án**. Thực chất là file `.zip` chứa cấu trúc giao diện (`.scm`), khối lệnh Blockly (`.bky`), tài nguyên (`assets/`) và cấu hình (`youngandroidproject/project.properties`). Dùng để sao lưu, nộp bài, hoặc import lại vào MIT App Inventor để chỉnh sửa tiếp.
- **`.apk` (Android Package Kit):** Tệp **cài đặt ứng dụng Android hoàn chỉnh** được biên dịch từ dự án. Dùng để cài trực tiếp lên điện thoại Android thật hoặc máy ảo giả lập.
- **`.aab` (Android App Bundle):** Tệp đóng gói chuẩn mới dùng khi muốn xuất bản ứng dụng lên cửa hàng **Google Play Store**.

---

## 5. Kết luận ngắn gọn
MIT App Inventor biến việc lập trình ứng dụng Android từ một kỹ năng tưởng chừng phức tạp thành một trải nghiệm **trực quan, nhanh chóng và dễ hiểu**, cực kỳ phù hợp cho sinh viên học tư duy lập trình sự kiện (event-driven programming), làm bài tập môn học, cũng như xây dựng nhanh các nguyên mẫu ứng dụng (prototype) kết nối IoT/Bluetooth hoặc tiện ích hằng ngày.
