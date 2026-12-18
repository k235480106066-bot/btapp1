# Phần 3 & 4: File APK, Mã QR, Cài Đặt Trên Máy Ảo Android Và Điện Thoại Thật

## 1. File APK làm gì với nó?

Sau khi hoàn thành dự án trên MIT App Inventor và chọn **Build → Android App (.apk)**, hệ thống biên dịch toàn bộ giao diện (`.scm`) và khối lệnh (`.bky`) sang ứng dụng Android thực thụ dưới dạng tệp **`.apk`** (*Android Package Kit*).

Bạn có thể làm những việc sau với file `GiaiPhuongTrinhBacNhat.apk`:
1. **Cài trực tiếp lên điện thoại Android thật** (chạy độc lập như mọi ứng dụng bình thường, không cần mạng Internet hay MIT AI2 Companion).
2. **Cài vào phần mềm giả lập (máy ảo Android)** trên Windows/macOS (LDPlayer, BlueStacks, NoxPlayer, Android Studio Emulator) để kiểm thử, trình chiếu hoặc demo trên máy tính.
3. **Chia sẻ & nộp bài:** Gửi qua Zalo, Google Drive, email, hoặc tải lên mục **GitHub Releases** để giảng viên và người khác tải về cài thử.
4. **Lưu trữ phiên bản:** Giữ lại bản đóng gói ổn định để đối chiếu khi nâng cấp tính năng ở phiên bản sau.

---

## 2. Mã QR làm gì với nó?

![Kết quả Build file APK và mã QR trên MIT App Inventor](../images/mit-build-apk-qr.jpg)

Khi bấm **Build → Android App (.apk)** hoàn tất, MIT App Inventor hiển thị một **mã QR** ngay cạnh nút *Download .apk now*.

- **Bản chất của mã QR này:** Nó mã hóa một **đường dẫn URL tải trực tiếp file `.apk`** vừa được tạo trên máy chủ đám mây của MIT.
- **Cách sử dụng:** Mở ứng dụng Camera (hoặc app quét QR / MIT AI2 Companion) trên điện thoại Android → chiếu vào mã QR trên màn hình máy tính → trình duyệt điện thoại tự động tải file `.apk` về máy → chạm để cài đặt ngay mà **không cần cắm cáp USB hay copy file trung gian**.
- **Lưu ý cực kỳ quan trọng:**
  - Đường link trong mã QR khi Build **chỉ có hiệu lực trong khoảng 2 giờ** (MIT tự động xóa file tạm để giải phóng máy chủ). Vì vậy hãy luôn bấm **Download .apk now** để lưu một bản cố định về máy tính!
  - Không nhầm lẫn với mã QR ở menu **Connect → AI Companion**: mã QR của *AI Companion* chỉ dùng để **chạy thử trực tiếp (live preview)** khi đang chỉnh sửa, tắt trình duyệt là không dùng được nữa; còn mã QR của *Build* tạo ra **ứng dụng độc lập** cài hẳn vào máy.

---

## 3. Cài đặt app chạy mô phỏng APK (Máy ảo Android trên máy tính)

Nếu chưa có điện thoại Android hoặc muốn demo ngay trên máy tính Windows, bạn dùng phần mềm giả lập Android (máy ảo chạy được file APK). Dưới đây là 3 lựa chọn phổ biến nhất:

| Công cụ giả lập | Đặc điểm | Phù hợp khi |
| :--- | :--- | :--- |
| **LDPlayer 9** *(Khuyên dùng)* | Nhẹ, khởi động nhanh (~15 giây), hỗ trợ kéo-thả APK trực tiếp | Máy tính cấu hình trung bình, cần test APK nhanh |
| **BlueStacks 5** | Phổ biến, giao diện thân thiện, hỗ trợ tốt nhiều phiên bản Android | Người dùng phổ thông trên Windows/macOS |
| **Android Studio Emulator (AVD)** | Giả lập chính chủ Google, hỗ trợ `adb install`, chọn đúng độ phân giải máy | Sinh viên CNTT đã cài sẵn Android Studio |

### Các bước cài đặt file `.apk` vào máy ảo (ví dụ với LDPlayer / BlueStacks)
1. **Bước 1 — Tải và cài đặt máy ảo:**
   - Truy cập trang chủ LDPlayer (<https://www.ldplayer.net/>) hoặc BlueStacks (<https://www.bluestacks.com/>) → tải bản cài đặt cho Windows → cài đặt và mở lên.
   - *(Lưu ý: Nên bật tính năng ảo hóa **Virtualization Technology / VT-x / SVM** trong BIOS nếu máy ảo báo chậm.)*
2. **Bước 2 — Cài file `GiaiPhuongTrinhBacNhat.apk` vào máy ảo:**
   - **Cách A (Kéo-thả trực tiếp):** Kéo file `.apk` từ Windows Explorer thả thẳng vào màn hình máy ảo đang chạy → máy ảo tự động cài trong vài giây.
   - **Cách B (Dùng nút cài APK có sẵn):** Nhấn biểu tượng **APK** ở thanh công cụ bên phải máy ảo (`Ctrl + 3` trên LDPlayer / `Ctrl + Shift + B` trên BlueStacks) → duyệt chọn file `GiaiPhuongTrinhBacNhat.apk` → **Open**.
   - **Cách C (Qua lệnh `adb` nếu dùng Android Studio Emulator):**
     ```bash
     adb devices
     adb install GiaiPhuongTrinhBacNhat.apk
     ```
3. **Bước 3 — Khởi chạy và kiểm thử:**
   - Nhấn vào biểu tượng **GiaiPTBacNhat** trên màn hình chính máy ảo để mở app, bấm qua lại giữa 3 màn hình và nhập thử các bộ số kiểm thử.

---

## 4. Cài đặt trên điện thoại thật Android

### Bước 1: Chuyển file APK sang điện thoại (chọn 1 trong 2 cách)
- **Cách 1 (Quét mã QR ngay sau khi Build):**
  1. Trên màn hình MIT App Inventor sau khi Build xong, mở Camera hoặc app quét QR trên điện thoại Android.
  2. Quét mã QR → nhấn vào đường link hiện ra → chọn **Tải xuống (Download)** file `GiaiPhuongTrinhBacNhat.apk`.
- **Cách 2 (Tải file `.apk` từ máy tính hoặc GitHub):**
  1. Chép file `GiaiPhuongTrinhBacNhat.apk` qua cáp USB vào thư mục `Download` trên điện thoại, hoặc gửi qua Google Drive / Zalo rồi bấm tải về.

### Bước 2: Bật quyền cài ứng dụng từ nguồn không xác định (Sideload)
Vì file `.apk` được cài trực tiếp mà không qua Google Play Store, Android sẽ hỏi xác nhận bảo mật ở lần đầu tiên:
1. Mở ứng dụng **Tệp của bạn (Files)** → vào mục **Tải xuống (Downloads)** → nhấn vào `GiaiPhuongTrinhBacNhat.apk`.
2. Nếu hiện thông báo chặn cài đặt từ trình duyệt/trình quản lý tệp, bấm **Cài đặt (Settings)** → gạt bật **Cho phép từ nguồn này (Allow from this source)** → quay lại.
3. Nhấn **Cài đặt (Install)**.
4. Nếu **Google Play Protect** hiện cảnh báo *"Ứng dụng không nhận diện được nhà phát triển"*, chọn **Chi tiết khác (More details)** → bấm **Vẫn cài đặt (Install anyway)**.

### Bước 3: Mở ứng dụng và sử dụng
- Sau khi thấy thông báo **Đã cài đặt ứng dụng (App installed)**, nhấn **Mở (Open)** để bắt đầu tương tác trực tiếp trên điện thoại Android thật.
