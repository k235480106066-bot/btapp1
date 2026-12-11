# Bài Tập Về Nhà: Tìm Hiểu & Xây Dựng Ứng Dụng Android 3 Màn Hình Với MIT App Inventor

> **Sinh viên thực hiện:** Thành — Lớp **K59KMT** — MSSV: **K235480106066**  
> **Trường:** Đại học Kỹ thuật Công nghiệp Thái Nguyên (TNUT)  
> **Email:** `k235480106066@tnut.edu.vn`  
> **Kho lưu trữ GitHub:** <https://github.com/k235480106066-bot/btapp1>

---

## Mục Lục Nhanh

1. [Phần 1: Hiểu biết về MIT App Inventor](#1-hiểu-biết-về-mit-app-inventor) *(Chi tiết: [docs/01-gioi-thieu-mit-app-inventor.md](docs/01-gioi-thieu-mit-app-inventor.md))*
2. [Phần 2: Hướng dẫn tạo ứng dụng 3 màn hình (Cực dễ cho người mới)](#2-hướng-dẫn-tạo-ứng-dụng-3-màn-hình-bằng-mit-app-inventor) *(Chi tiết: [docs/02-huong-dan-tao-app-3-man-hinh.md](docs/02-huong-dan-tao-app-3-man-hinh.md))*
3. [Phần 3: File APK làm gì? Mã QR làm gì?](#3-kết-quả-build-file-apk-và-mã-qr-dùng-để-làm-gì) *(Chi tiết: [docs/03-apk-qr-va-cai-dat.md](docs/03-apk-qr-va-cai-dat.md))*
4. [Phần 4: Cài đặt lên máy ảo Android & Điện thoại thật](#4-cài-đặt-ứng-dụng-lên-máy-ảo-android-và-điện-thoại-thật)
5. [Phần 5: Tương tác, Kiểm thử & Đánh giá kết quả](#5-sử-dụng-thành-quả-kiểm-thử-và-đánh-giá-kết-quả) *(Chi tiết: [docs/04-kiem-thu-va-danh-gia.md](docs/04-kiem-thu-va-danh-gia.md))*
6. [Phần 6: Cấu trúc dự án & Quy trình đưa lên GitHub (Commit & Push)](#6-cấu-trúc-dự-án--quy-trình-đưa-lên-github)

---

## Ảnh Minh Chứng Thực Tế Ứng Dụng Trên Điện Thoại Android

Bài toán được chọn là bài toán **siêu dễ, trực quan và quen thuộc**: **Giải phương trình bậc nhất $ax + b = 0$** (tự động kiểm tra dữ liệu đầu vào và biện luận đủ 3 trường hợp nghiệm). Dưới đây là ảnh chụp màn hình thực tế sau khi biên dịch file `.apk` từ MIT App Inventor và cài đặt trên điện thoại Android thật:

| Màn hình 1: `Screen1` (Trang chủ) | Màn hình 2: `Screen_TacGia` (Tác giả) | Màn hình 3: `Screen_GiaiToan` (Giải toán) |
| :---: | :---: | :---: |
| <img src="images/screen1-trang-chu.jpg" width="240" alt="Screen 1 - Trang chủ" /> | <img src="images/screen2-tac-gia.jpg" width="240" alt="Screen 2 - Thông tin tác giả" /> | <img src="images/screen3-giai-toan.jpg" width="240" alt="Screen 3 - Giải toán" /> |
| Thông báo bài toán + 2 nút: **Vào giải toán** & **Xem thông tin tác giả** | Hiển thị thông tin tác giả + nút **Quay lại màn hình chính** | Kiểm thử thực tế `a = 3`, `b = -9` → `x = 3.0000` |

> **Dùng ngay mã nguồn MIT App Inventor:** Tải file [`app/GiaiPhuongTrinhBacNhat.aia`](app/GiaiPhuongTrinhBacNhat.aia) → mở <https://ai2.appinventor.mit.edu/> → chọn **Projects → Import project (.aia) from my computer** là mở được toàn bộ 3 màn hình + khối lệnh và bấm **Build → Android App (.apk)** ngay lập tức!  
> Ngoài ra có thể mở trực tiếp file [`demo/index.html`](demo/index.html) trên trình duyệt để trải nghiệm nhanh giao diện và logic 3 màn hình.

---

## 1. Hiểu Biết Về MIT App Inventor

### 1.1. MIT App Inventor là gì?
**MIT App Inventor** là một nền tảng phát triển ứng dụng di động (chủ yếu cho **Android**, có hỗ trợ xem thử trên **iOS**) chạy hoàn toàn **trên trình duyệt web** (không cần cài IDE nặng như Android Studio). Nền tảng do Google khởi xướng và hiện được **Viện Công nghệ Massachusetts (MIT)** phát triển và duy trì miễn phí tại <https://ai2.appinventor.mit.edu/>.

Điểm đặc biệt nhất của MIT App Inventor là tư duy lập trình **No-code / Low-code trực quan bằng kéo-thả khối lệnh (Google Blockly)** — giống như ghép hình LEGO:
- Không phải nhớ cú pháp phức tạp hay sợ lỗi thiếu dấu `;`, ngoặc `{}` như Java/Kotlin.
- Chỉ cần kéo các thành phần giao diện (Nút bấm, Ô nhập chữ, Nhãn hiển thị...) vào màn hình, rồi lắp ghép các khối lệnh theo ngữ nghĩa tiếng Anh tự nhiên (`when btnGiai.Click do ...`).

### 1.2. Hai khu vực làm việc cốt lõi
Làm app trên MIT App Inventor chỉ xoay quanh **2 tab** duy nhất (nút chuyển ở góc trên bên phải):

| Khu vực | Vai trò | Ví dụ trong ứng dụng này |
| :--- | :--- | :--- |
| **Designer** *(Thiết kế)* | Kéo-thả giao diện và chỉnh thuộc tính (màu sắc, cỡ chữ, chiều rộng, căn lề). Gồm 4 cột: **Palette** (kho linh kiện) → **Viewer** (màn hình điện thoại mẫu) → **Components** (cây thành phần) → **Properties** (thuộc tính). | Kéo `Label` (hiển thị chữ), `TextBox` (ô nhập `a`, `b`), `Button` (nút bấm), `VerticalArrangement` / `HorizontalArrangement` (khung bố cục). |
| **Blocks** *(Lập trình khối)* | Lắp ghép logic xử lý khi người dùng tương tác (bấm nút, chuyển màn hình, tính toán, kiểm tra điều kiện). | Kéo khối `when btnVaoGiaiToan.Click` gắn với `open another screen "Screen_GiaiToan"`; hoặc ghép `if - else if - else` để biện luận phương trình $ax + b = 0$. |

### 1.3. Luồng chuyển màn hình trong ứng dụng

```mermaid
flowchart LR
    S1["Màn hình 1: Screen1<br/>Thông báo bài toán ax + b = 0"]
    S2["Màn hình 2: Screen_TacGia<br/>Thông tin tác giả"]
    S3["Màn hình 3: Screen_GiaiToan<br/>Nhập a, b -> Bấm Giải -> Output"]

    S1 -- "Bấm nút: Xem thông tin tác giả" --> S2
    S1 -- "Bấm nút: Vào giải toán" --> S3
    S2 -- "Bấm nút: Quay lại (close screen)" --> S1
    S3 -- "Bấm nút: Quay lại (close screen)" --> S1
```

### 1.4. Ưu điểm và hạn chế
- **Ưu điểm:** Miễn phí 100%, chạy trên mọi máy tính yếu chỉ cần trình duyệt; học trong 15–30 phút là làm được app chạy thật trên điện thoại; kiểm thử tức thì qua mã QR (**MIT AI2 Companion**); hỗ trợ sẵn cảm biến, GPS, Camera, TinyDB, Web API...
- **Hạn chế:** Giao diện chưa linh hoạt sâu như Flutter/React Native/Kotlin native; ít phù hợp cho dự án doanh nghiệp quy mô rất lớn hoặc đồ họa 3D phức tạp.

---

## 2. Hướng Dẫn Tạo Ứng Dụng 3 Màn Hình Bằng MIT App Inventor

> **Mục tiêu trình bày:** Ai chưa từng lập trình mobile cũng chỉ mất **10–15 phút** là tự tạo xong ứng dụng này! Xem bản hướng dẫn chi tiết kèm bảng thuộc tính từng component tại [docs/02-huong-dan-tao-app-3-man-hinh.md](docs/02-huong-dan-tao-app-3-man-hinh.md).

### Bước 1: Tạo tài khoản và khởi tạo dự án (1 phút)
1. Truy cập <https://ai2.appinventor.mit.edu/> và đăng nhập bằng **tài khoản Google (Gmail)**.
2. Chọn **Projects → Start new project**, đặt tên `GiaiPhuongTrinhBacNhat` (viết liền không dấu) → bấm **OK**.

### Bước 2: Thiết kế Màn hình 1 — `Screen1` (Trang chủ thông báo bài toán)
- **Tab Designer:**
  1. Kéo `VerticalArrangement` (`vaHeader`) cho phần tiêu đề xanh dương, đặt bên trong 2 `Label` (`lblAppTitle`: `"GIẢI PHƯƠNG TRÌNH BẬC NHẤT"` và `lblSubTitle`).
  2. Kéo `VerticalArrangement` (`vaCardBaiToan`, nền trắng, `Width = 90%`) chứa `lblTieuDeBaiToan`, `lblCongThuc` (`"ax + b = 0"`) và `lblMoTaBaiToan` giải thích cách giải.
  3. Kéo 2 nút `Button` đặt tên rõ ràng:
     - `btnVaoGiaiToan` — Text: `"VÀO GIẢI TOÁN"`
     - `btnXemTacGia` — Text: `"XEM THÔNG TIN TÁC GIẢ"`
- **Tab Blocks:** Chỉ cần ghép **2 cụm khối** siêu ngắn:
  ```text
  when btnVaoGiaiToan.Click
  do   open another screen screenName "Screen_GiaiToan"

  when btnXemTacGia.Click
  do   open another screen screenName "Screen_TacGia"
  ```

### Bước 3: Tạo Màn hình 2 — `Screen_TacGia` (Thông tin tác giả)
1. Trên thanh công cụ phía trên, bấm **Add Screen...** → nhập tên `Screen_TacGia` → **OK**.
2. **Tab Designer:** Kéo `VerticalArrangement` tiêu đề, một `Label` (`lblInfoTacGia`) ghi đầy đủ Họ tên, Lớp, MSSV, Trường, Email, GitHub và một nút `btnQuayLai` (`"QUAY LẠI MÀN HÌNH CHÍNH"`).
3. **Tab Blocks:** Chỉ cần **1 cụm khối**:
   ```text
   when btnQuayLai.Click
   do   close screen
   ```
   *(Mẹo hay: Dùng `close screen` thay vì `open another screen "Screen1"` giúp không bị chồng nhiều màn hình trong bộ nhớ RAM điện thoại!)*

### Bước 4: Tạo Màn hình 3 — `Screen_GiaiToan` (Nhập input, nút giải, output)
1. Bấm **Add Screen...** → nhập tên `Screen_GiaiToan` → **OK**.
2. **Tab Designer:**
   - **Phần Input:** 2 nhãn `Label` (`Nhập hệ số a:`, `Nhập hệ số b:`) và 2 ô nhập `TextBox` (`txtA`, `txtB`).
   - **Phần Nút bấm:** Đặt `HorizontalArrangement` chứa nút `btnGiai` (`"GIẢI TOÁN"`) và nút `btnLamMoi` (`"LÀM MỚI"`).
   - **Phần Output:** Đặt `VerticalArrangement` nền xanh nhạt (`#ECFDF5`) chứa `lblTieuDeKQ` và `lblKetQua` để hiển thị nghiệm.
   - Cuối cùng thêm nút `btnQuayLai`.
3. **Tab Blocks:** Lắp khối `when btnGiai.Click` theo đúng tư duy đời thực:
   ```text
   when btnGiai.Click
   do
     if (is empty? trim(txtA.Text)) or (is empty? trim(txtB.Text))
       then set lblKetQua.Text to "⚠️ Vui lòng nhập đầy đủ cả hai hệ số a và b!"
     else if (not is a number? trim(txtA.Text)) or (not is a number? trim(txtB.Text))
       then set lblKetQua.Text to "❌ Lỗi: Hệ số a và b phải là số hợp lệ (ví dụ: 2, -5, 3.5)."
     else
       if trim(txtA.Text) = 0
         then if trim(txtB.Text) = 0
                then set lblKetQua.Text to "ℹ️ Phương trình: 0x + 0 = 0 → VÔ SỐ NGHIỆM."
                else set lblKetQua.Text to join("ℹ️ Phương trình: 0x + (", trim(txtB.Text), ") = 0 → VÔ NGHIỆM.")
         else
           set lblKetQua.Text to join("✅ Phương trình: ", trim(txtA.Text), "x + (", trim(txtB.Text), ") = 0\nNghiệm duy nhất: x = -b / a = ", format as decimal( (-trim(txtB.Text)) / trim(txtA.Text), 4 ))
   ```
   Và 2 khối phụ cho nút `btnLamMoi` (xóa rỗng `txtA`, `txtB`, đặt lại `lblKetQua`) và `btnQuayLai` (`close screen`).

### Bước 5: Xuất file `.aia` và biên dịch ra file `.apk` + Mã QR
- **Lưu mã nguồn dự án (`.aia`):** Chọn **Projects → Export selected project (.aia) to my computer** (chính là file [`app/GiaiPhuongTrinhBacNhat.aia`](app/GiaiPhuongTrinhBacNhat.aia) trong repo này).
- **Biên dịch ứng dụng Android (`.apk` + QR):** Chọn menu **Build → Android App (.apk)** → chờ thanh tiến trình chạy đến `100%` (khoảng 20–40 giây) → màn hình sẽ hiện ra **1 mã QR** và nút **Download .apk now**.

---

## 3. Kết Quả Build: File APK và Mã QR Dùng Để Làm Gì?

### 3.1. File `.apk` dùng để làm gì?
**APK** *(Android Package Kit)* là tệp gói cài đặt hoàn chỉnh của một ứng dụng Android (tương tự file `.exe` / `.msi` trên Windows). Khi có file `GiaiPhuongTrinhBacNhat.apk`, ta dùng để:
1. **Cài trực tiếp lên điện thoại Android thật** (chép qua cáp USB, Google Drive, Zalo, hoặc tải trực tiếp từ trình duyệt).
2. **Cài vào máy ảo giả lập Android trên máy tính** (LDPlayer, BlueStacks, NoxPlayer, Android Studio Emulator) để chạy thử và quay/chụp báo cáo ngay cả khi không có máy Android.
3. **Lưu trữ lâu dài, chia sẻ cho giảng viên / bạn bè** hoặc đính kèm vào **GitHub Releases** để bất kỳ ai cũng có thể tải về dùng độc lập mà **không cần** ứng dụng MIT AI2 Companion nữa.

### 3.2. Mã QR dùng để làm gì?
Trong MIT App Inventor có **2 loại mã QR** cần phân biệt rõ:

| Loại mã QR | Vị trí tạo | Mục đích sử dụng | Thời hạn |
| :--- | :--- | :--- | :--- |
| **QR khi Build (`Build → Android App (.apk)`)** | Sau khi biên dịch xong APK | Dùng camera điện thoại Android (hoặc trình quét QR trong MIT AI2 Companion) quét để **mở link tải trực tiếp file `.apk`** về máy và cài đặt ngay — không cần cắm dây cáp hay gửi file qua máy tính. | **Tạm thời ~2 giờ** trên server MIT (sau 2 giờ link hết hạn, cần dùng file `.apk` đã tải về máy). |
| **QR khi Connect (`Connect → AI Companion`)** | Trong lúc đang thiết kế app | Quét bằng ứng dụng **MIT AI2 Companion** trên điện thoại (cùng Wi-Fi với máy tính) để **xem thử app trực tiếp theo thời gian thực** (sửa nút trên web là điện thoại đổi ngay lập tức), không cài thành app riêng. | Chỉ dùng trong phiên kết nối hiện tại. |

---

## 4. Cài Đặt Ứng Dụng Lên Máy Ảo Android Và Điện Thoại Thật

*(Xem hướng dẫn đầy đủ kèm mẹo xử lý lỗi tại [docs/03-apk-qr-va-cai-dat.md](docs/03-apk-qr-va-cai-dat.md))*

### 4.1. Cài đặt app chạy mô phỏng APK (máy ảo Android trên Windows)
Ta có thể chọn một trong các phần mềm giả lập phổ biến và nhẹ như **LDPlayer**, **BlueStacks**, **NoxPlayer**, hoặc **Android Studio Emulator**:
1. **Cài đặt máy ảo:** Tải và cài đặt **LDPlayer 9** (hoặc **BlueStacks 5**) trên Windows, sau đó khởi động máy ảo Android.
2. **Cài file `.apk` vào máy ảo** (chọn 1 trong 3 cách siêu nhanh):
   - **Cách 1 (Kéo-thả — dễ nhất):** Mở thư mục chứa file `GiaiPhuongTrinhBacNhat.apk`, giữ chuột kéo thẳng file thả vào màn hình máy ảo Android → máy ảo tự động cài đặt trong 3–5 giây.
   - **Cách 2 (Nút APK trên thanh công cụ):** Nhấn biểu tượng **Install APK** (phím tắt `Ctrl + 3` trên LDPlayer hoặc `Ctrl + Shift + B` trên BlueStacks) → chọn file `.apk`.
   - **Cách 3 (Dòng lệnh ADB với Android Studio Emulator):**
     ```bash
     adb install GiaiPhuongTrinhBacNhat.apk
     ```
3. Sau khi biểu tượng **GiaiPTBacNhat** xuất hiện trên màn hình chính máy ảo, nhấp vào để mở và sử dụng như điện thoại thật.

### 4.2. Cài đặt trên điện thoại Android thật
1. **Lấy file cài đặt:**
   - **Cách nhanh nhất (Quét QR):** Sau khi bấm `Build → Android App (.apk)` trên MIT App Inventor, dùng điện thoại Android quét mã QR hiện trên màn hình để tải file `.apk`.
   - **Hoặc gửi file `.apk`:** Tải file `.apk` về máy tính rồi gửi sang điện thoại qua cáp USB / Google Drive / Zalo.
2. **Cấp quyền cài đặt nguồn ngoài CH Play:**
   - Nhấn mở file `GiaiPhuongTrinhBacNhat.apk` trong thư mục *Tải xuống (Downloads)*.
   - Nếu Android hỏi quyền, chọn **Cài đặt (Settings) → Cho phép từ nguồn này (Allow from this source)**.
   - Nếu Google Play Protect hiện cảnh báo ứng dụng chưa phát hành trên CH Play, chọn **Chi tiết khác (More details) → Vẫn cài đặt (Install anyway)** (vì đây là ứng dụng do chính mình tự build từ MIT App Inventor).
3. Nhấn **Cài đặt (Install)** → chờ vài giây → nhấn **Mở (Open)** để chạy ứng dụng.

---

## 5. Sử Dụng Thành Quả: Kiểm Thử Và Đánh Giá Kết Quả

*(Xem báo cáo chi tiết từng bước tương tác tại [docs/04-kiem-thu-va-danh-gia.md](docs/04-kiem-thu-va-danh-gia.md))*

### 5.1. Kịch bản tương tác & bảng kết quả kiểm thử (Test Cases)

| STT | Màn hình / Thao tác | Dữ liệu đầu vào (Input) | Kết quả mong đợi (Expected Output) | Kết quả thực tế | Trạng thái |
| :---: | :--- | :--- | :--- | :--- | :---: |
| 1 | `Screen1`: Bấm **XEM THÔNG TIN TÁC GIẢ** | *(Không)* | Chuyển sang `Screen_TacGia`, hiện thông tin sinh viên Thành (K59KMT - K235480106066) | Hiển thị đúng, bấm **QUAY LẠI** về `Screen1` mượt mà | Đạt |
| 2 | `Screen1`: Bấm **VÀO GIẢI TOÁN** | *(Không)* | Chuyển sang `Screen_GiaiToan` | Mở đúng giao diện nhập `a`, `b` | Đạt |
| 3 | `Screen_GiaiToan`: Nghiệm nguyên dương *(ảnh minh chứng thực tế)* | `a = 3`, `b = -9` | `✅ Phương trình: 3x + (-9) = 0` → `x = 3.0000` | Đúng tuyệt đối (`3.0000`) | Đạt |
| 4 | `Screen_GiaiToan`: Nghiệm thập phân âm | `a = 3`, `b = 5` | `✅ Phương trình: 3x + (5) = 0` → `x = -1.6667` | Làm tròn 4 chữ số thập phân chuẩn (`-1.6667`) | Đạt |
| 5 | `Screen_GiaiToan`: Phương trình vô nghiệm | `a = 0`, `b = 7` | `ℹ️ Phương trình: 0x + (7) = 0` → `VÔ NGHIỆM` | Không bị lỗi chia cho 0, kết luận chính xác | Đạt |
| 6 | `Screen_GiaiToan`: Phương trình vô số nghiệm | `a = 0`, `b = 0` | `ℹ️ Phương trình: 0x + 0 = 0` → `VÔ SỐ NGHIỆM` | Kết luận chính xác | Đạt |
| 7 | `Screen_GiaiToan`: Bỏ trống input | `a = ""`, `b = "4"` | `⚠️ Vui lòng nhập đầy đủ cả hai hệ số a và b!` | Bắt lỗi hợp lệ, không crash app | Đạt |
| 8 | `Screen_GiaiToan`: Nhập chữ cái sai định dạng | `a = "abc"`, `b = "2"` | `❌ Lỗi: Hệ số a và b phải là số hợp lệ...` | Bắt lỗi hợp lệ, không crash app | Đạt |
| 9 | `Screen_GiaiToan`: Bấm **LÀM MỚI** | Đang có số trong `txtA`, `txtB` | Xóa trắng 2 ô nhập, đặt lại khung kết quả | Hoạt động chính xác | Đạt |

### 5.2. Đánh giá thành quả
- **Đáp ứng yêu cầu đề bài:** Đầy đủ 100% yêu cầu gồm 3 màn hình rõ ràng (`Screen1`, `Screen_TacGia`, `Screen_GiaiToan`), 2 nút điều hướng từ trang chủ, nhập được input, bấm nút giải và hiển thị output trực quan.
- **Độ chính xác & ổn định:** Xử lý trọn vẹn mọi trường hợp đặc biệt ($a=0, b=0$; $a=0, b\neq 0$; số âm; số thập phân; để trống; nhập chữ) mà không xảy ra lỗi chia cho 0 hay văng ứng dụng.
- **Trải nghiệm người dùng (UI/UX):** Bố cục chia thẻ (Card) gọn gàng, màu sắc tương phản dễ nhìn, cỡ chữ lớn dễ bấm trên cả máy ảo và điện thoại thật.
- **Hướng phát triển thêm:** Có thể mở rộng thêm màn hình giải phương trình bậc hai $ax^2 + bx + c = 0$, lưu lịch sử các phép tính bằng `TinyDB`, và bổ sung biểu đồ minh họa đường thẳng $y = ax + b$.

---

## 6. Cấu Trúc Dự Án & Quy Trình Đưa Lên GitHub

### 6.1. Cấu trúc thư mục kho lưu trữ
```text
btapp1/
├── README.md                                  # Báo cáo tổng hợp & hướng dẫn từng bước
├── app/
│   ├── GiaiPhuongTrinhBacNhat.aia             # File dự án MIT App Inventor chuẩn (Import trực tiếp)
│   └── source_extracted/                      # Mã nguồn giải nén (.scm, .bky, project.properties)
├── docs/
│   ├── 01-gioi-thieu-mit-app-inventor.md      # Chi tiết Phần 1: Hiểu biết về MIT App Inventor
│   ├── 02-huong-dan-tao-app-3-man-hinh.md     # Chi tiết Phần 2: Hướng dẫn Designer & Blocks
│   ├── 03-apk-qr-va-cai-dat.md                # Chi tiết Phần 3 & 4: APK, QR, Máy ảo & Điện thoại thật
│   └── 04-kiem-thu-va-danh-gia.md             # Chi tiết Phần 5: Kiểm thử & Đánh giá kết quả
├── images/
│   ├── screen1-trang-chu.jpg                  # Ảnh chụp thực tế Màn hình 1 trên Android
│   ├── screen2-tac-gia.jpg                    # Ảnh chụp thực tế Màn hình 2 trên Android
│   └── screen3-giai-toan.jpg                  # Ảnh chụp thực tế Màn hình 3 trên Android
└── demo/
    └── index.html                             # Bản mô phỏng tương tác 3 màn hình trên trình duyệt
```

### 6.2. Các lệnh Git (Commit & Push lên GitHub)
```bash
# 1. Khởi tạo kho lưu trữ Git tại thư mục dự án
git init

# 2. Liên kết tới repository GitHub
git remote add origin https://github.com/k235480106066-bot/btapp1.git

# 3. Thêm toàn bộ tệp vào vùng chờ (staging)
git add .

# 4. Tạo commit mô tả nội dung bài tập
git commit -m "Hoan thanh bai tap MIT App Inventor 3 man hinh giai phuong trinh bac nhat"

# 5. Đổi tên nhánh mặc định sang main và đẩy code lên GitHub
git branch -M main
git push -u origin main
```
