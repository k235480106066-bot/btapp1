<div align="center">

**ĐẠI HỌC THÁI NGUYÊN**  
**TRƯỜNG ĐẠI HỌC KỸ THUẬT CÔNG NGHIỆP (TNUT)**

---

# BÁO CÁO BÀI TẬP VỀ NHÀ

## TÌM HIỂU NỀN TẢNG MIT APP INVENTOR VÀ XÂY DỰNG ỨNG DỤNG ANDROID 3 MÀN HÌNH GIẢI PHƯƠNG TRÌNH BẬC NHẤT

</div>

<br/>

| Thông tin | Nội dung |
| :--- | :--- |
| **Sinh viên thực hiện** | Thành |
| **Lớp** | K59KMT |
| **Mã số sinh viên** | K235480106066 |
| **Email** | `k235480106066@tnut.edu.vn` |
| **Công cụ thực hiện** | MIT App Inventor 2 (<https://ai2.appinventor.mit.edu/>), Git & GitHub |
| **Kho lưu trữ GitHub** | <https://github.com/k235480106066-bot/btapp1> |
| **Tệp dự án nguồn (`.aia`)** | [`app/GiaiPhuongTrinhBacNhat.aia`](app/GiaiPhuongTrinhBacNhat.aia) |

---

## LỜI MỞ ĐẦU

Trong bối cảnh phát triển mạnh mẽ của các thiết bị di động, nhu cầu tiếp cận và xây dựng ứng dụng Android một cách nhanh chóng ngày càng trở nên thiết yếu đối với sinh viên ngành kỹ thuật và công nghệ. Tuy nhiên, việc bắt đầu lập trình di động bằng các bộ công cụ truyền thống như Android Studio kết hợp Java/Kotlin thường đòi hỏi cấu hình máy tính cao và thời gian làm quen tương đối dài.

**MIT App Inventor** ra đời như một giải pháp lập trình trực quan trên nền tảng web, giúp người học dễ dàng thiết kế giao diện và xây dựng logic ứng dụng thông qua thao tác kéo – thả các khối lệnh. Bài báo cáo này trình bày tổng quan kiến thức về MIT App Inventor, hướng dẫn chi tiết từng bước xây dựng một ứng dụng Android gồm 3 màn hình giải bài toán cơ bản (*giải phương trình bậc nhất $ax + b = 0$*) theo hướng dễ tiếp cận cho người mới, giải thích cách sử dụng kết quả biên dịch (tệp `.apk` và mã QR), quy trình cài đặt trên máy ảo giả lập cũng như điện thoại Android thật, kết quả kiểm thử thực tế và quy trình quản lý mã nguồn trên GitHub.

---

## MỤC LỤC

- [CHƯƠNG 1. TỔNG QUAN VỀ MIT APP INVENTOR](#chương-1-tổng-quan-về-mit-app-inventor)
  - [1.1. Khái niệm và nguồn gốc phát triển](#11-khái-niệm-và-nguồn-gốc-phát-triển)
  - [1.2. Kiến trúc môi trường làm việc (Designer và Blocks)](#12-kiến-trúc-môi-trường-làm-việc-designer-và-blocks)
  - [1.3. Các định dạng tệp trong MIT App Inventor](#13-các-định-dạng-tệp-trong-mit-app-inventor)
  - [1.4. Đánh giá ưu điểm và hạn chế](#14-đánh-giá-ưu-điểm-và-hạn-chế)
- [CHƯƠNG 2. HƯỚNG DẪN XÂY DỰNG ỨNG DỤNG ANDROID 3 MÀN HÌNH](#chương-2-hướng-dẫn-xây-dựng-ứng-dụng-android-3-màn-hình)
  - [2.1. Phân tích bài toán và sơ đồ luồng hoạt động](#21-phân-tích-bài-toán-và-sơ-đồ-luồng-hoạt-động)
  - [2.2. Hướng dẫn thiết kế giao diện (Chế độ Designer)](#22-hướng-dẫn-thiết-kế-giao-diện-chế-độ-designer)
  - [2.3. Hướng dẫn lập trình khối lệnh (Chế độ Blocks)](#23-hướng-dẫn-lập-trình-khối-lệnh-chế-độ-blocks)
  - [2.4. Xuất mã nguồn và biên dịch ứng dụng](#24-xuất-mã-nguồn-và-biên-dịch-ứng-dụng)
- [CHƯƠNG 3. KẾT QUẢ BIÊN DỊCH (APK, QR) VÀ QUY TRÌNH CÀI ĐẶT](#chương-3-kết-quả-biên-dịch-apk-qr-và-quy-trình-cài-đặt)
  - [3.1. Vai trò và công dụng của tệp APK](#31-vai-trò-và-công-dụng-của-tệp-apk)
  - [3.2. Vai trò và phân loại mã QR trong MIT App Inventor](#32-vai-trò-và-phân-loại-mã-qr-trong-mit-app-inventor)
  - [3.3. Cài đặt ứng dụng trên phần mềm giả lập Android (Máy ảo)](#33-cài-đặt-ứng-dụng-trên-phần-mềm-giả-lập-android-máy-ảo)
  - [3.4. Cài đặt ứng dụng trên điện thoại Android thật](#34-cài-đặt-ứng-dụng-trên-điện-thoại-android-thật)
- [CHƯƠNG 4. KẾT QUẢ THỰC NGHIỆM, KIỂM THỬ VÀ ĐÁNH GIÁ](#chương-4-kết-quả-thực-nghiệm-kiểm-thử-và-đánh-giá)
  - [4.1. Minh chứng giao diện ứng dụng chạy thực tế trên điện thoại Android](#41-minh-chứng-giao-diện-ứng-dụng-chạy-thực-tế-trên-điện-thoại-android)
  - [4.2. Kịch bản tương tác và kết quả kiểm thử](#42-kịch-bản-tương-tác-và-kết-quả-kiểm-thử)
  - [4.3. Đánh giá thành quả và hướng phát triển](#43-đánh-giá-thành-quả-và-hướng-phát-triển)
- [CHƯƠNG 5. TỔ CHỨC MÃ NGUỒN VÀ ĐƯA DỰ ÁN LÊN GITHUB](#chương-5-tổ-chức-mã-nguồn-và-đưa-dự-án-lên-github)
- [KẾT LUẬN](#kết-luận)

---

## CHƯƠNG 1. TỔNG QUAN VỀ MIT APP INVENTOR

### 1.1. Khái niệm và nguồn gốc phát triển
**MIT App Inventor** (<https://ai2.appinventor.mit.edu/>) là một nền tảng phát triển ứng dụng di động mã nguồn mở hoạt động hoàn toàn trên nền web (cloud-based), cho phép tạo ra các ứng dụng chạy thực tế trên hệ điều hành **Android** và hỗ trợ kiểm thử trên **iOS**. Nền tảng này được Google khởi xướng vào năm 2010 và hiện do **Viện Công nghệ Massachusetts (MIT)** quản lý, phát triển và cung cấp miễn phí.

Thay vì phải viết mã nguồn văn bản theo cú pháp phức tạp, MIT App Inventor áp dụng mô hình lập trình hướng sự kiện (*event-driven programming*) kết hợp ngôn ngữ khối trực quan **Google Blockly**. Nhờ cơ chế lắp ghép từng khối lệnh giống như trò chơi xếp hình, người học không gặp các lỗi cú pháp phổ biến và có thể tập trung hoàn toàn vào tư duy thuật toán cũng như trải nghiệm người dùng.

### 1.2. Kiến trúc môi trường làm việc (Designer và Blocks)
Toàn bộ quá trình xây dựng ứng dụng trên MIT App Inventor được tách gọn thành **hai chế độ làm việc chính**, chuyển đổi dễ dàng ở góc trên bên phải màn hình:

*Bảng 1.1. So sánh hai khu vực làm việc chính trong MIT App Inventor*

| Chế độ | Thành phần cấu tạo | Chức năng chính |
| :--- | :--- | :--- |
| **Designer** *(Thiết kế giao diện)* | Gồm 4 khung từ trái sang phải: **Palette** (kho linh kiện), **Viewer** (màn hình mô phỏng), **Components** (cây quản lý thành phần), **Properties** (thuộc tính). | Cho phép kéo – thả các thành phần giao diện hiển thị (`Label`, `Button`, `TextBox`, `VerticalArrangement`, `HorizontalArrangement`...) và thành phần chạy ngầm (`TinyDB`, `Clock`, `Sensor`...) rồi tinh chỉnh màu sắc, cỡ chữ, kích thước và căn lề. |
| **Blocks** *(Lập trình khối lệnh)* | Gồm 2 khung: **Blocks** (kho khối lệnh dựng sẵn và khối của từng thành phần) và **Viewer** (vùng lắp ghép logic). | Xây dựng hành vi xử lý của ứng dụng: phản hồi khi người dùng bấm nút (`when Button.Click`), chuyển đổi giữa các màn hình, kiểm tra dữ liệu đầu vào, thực hiện phép toán và cập nhật kết quả hiển thị. |

### 1.3. Các định dạng tệp trong MIT App Inventor
Trong quá trình phát triển và đóng gói ứng dụng, người dùng cần nắm rõ ba định dạng tệp cốt lõi:

1. **Tệp `.aia` (App Inventor Archive):** Tệp mã nguồn dự án (cấu trúc nén ZIP), lưu giữ toàn bộ bố cục giao diện (`.scm`), logic khối lệnh (`.bky`), tệp cấu hình (`project.properties`) và tài nguyên đi kèm (`assets/`). Tệp này dùng để lưu trữ, nộp bài và nhập ngược lại vào MIT App Inventor để chỉnh sửa bất kỳ lúc nào.
2. **Tệp `.apk` (Android Package Kit):** Tệp gói cài đặt hoàn chỉnh dành cho hệ điều hành Android sau khi biên dịch từ dự án.
3. **Tệp `.aab` (Android App Bundle):** Tệp đóng gói theo chuẩn xuất bản hiện đại khi đưa ứng dụng lên kho ứng dụng Google Play Store.

### 1.4. Đánh giá ưu điểm và hạn chế
*Bảng 1.2. Đánh giá tổng quan về MIT App Inventor*

| Ưu điểm nổi bật | Hạn chế cần lưu ý |
| :--- | :--- |
| - Miễn phí 100%, hoạt động trực tiếp trên trình duyệt web, không đòi hỏi máy tính cấu hình cao.<br>- Dễ học, dễ làm: người mới chỉ cần 15–30 phút là có thể tạo ứng dụng chạy thật.<br>- Hỗ trợ kiểm thử trực tiếp trên điện thoại theo thời gian thực thông qua **MIT AI2 Companion**.<br>- Tích hợp sẵn nhiều thành phần phần cứng (Camera, GPS, cảm biến, Bluetooth, lưu trữ cục bộ). | - Khả năng tùy biến giao diện và hiệu ứng đồ họa chuyên sâu còn hạn chế so với lập trình native (Kotlin/Java) hoặc Flutter/React Native.<br>- Chưa phù hợp với các dự án thương mại quy mô lớn cần kiến trúc đa tầng phức tạp hoặc tối ưu hiệu năng đồ họa cao. |

---

## CHƯƠNG 2. HƯỚNG DẪN XÂY DỰNG ỨNG DỤNG ANDROID 3 MÀN HÌNH

### 2.1. Phân tích bài toán và sơ đồ luồng hoạt động
Để minh họa rõ tính đơn giản, trực quan của MIT App Inventor đồng thời đáp ứng trọn vẹn yêu cầu đề bài, bài báo cáo lựa chọn bài toán quen thuộc: **Giải phương trình bậc nhất một ẩn $ax + b = 0$**.

- **Đầu vào (Input):** Hai hệ số thực $a$ và $b$ do người dùng nhập từ bàn phím.
- **Xử lý và biện luận:**
  - Kiểm tra dữ liệu rỗng hoặc không phải định dạng số hợp lệ nhằm tránh lỗi chương trình.
  - Nếu $a = 0$ và $b = 0$: Kết luận phương trình có **vô số nghiệm**.
  - Nếu $a = 0$ và $b \neq 0$: Kết luận phương trình **vô nghiệm**.
  - Nếu $a \neq 0$: Tính nghiệm duy nhất $x = -\dfrac{b}{a}$ (làm tròn 4 chữ số thập phân).
- **Cấu trúc 3 màn hình và luồng điều hướng:**

```mermaid
flowchart LR
    S1["Màn hình 1: Screen1<br/>Thông báo bài toán ax + b = 0<br/>(2 nút điều hướng)"]
    S2["Màn hình 2: Screen_TacGia<br/>Thông tin tác giả"]
    S3["Màn hình 3: Screen_GiaiToan<br/>Nhập a, b -> Bấm Giải -> Output"]

    S1 -- "Nhấn: XEM THÔNG TIN TÁC GIẢ" --> S2
    S1 -- "Nhấn: VÀO GIẢI TOÁN" --> S3
    S2 -- "Nhấn: QUAY LẠI (close screen)" --> S1
    S3 -- "Nhấn: QUAY LẠI (close screen)" --> S1
```

*Hình 2.1. Sơ đồ luồng chuyển đổi giữa 3 màn hình trong ứng dụng*

### 2.2. Hướng dẫn thiết kế giao diện (Chế độ Designer)

Để người mới dễ dàng làm theo từ đầu, quy trình khởi tạo chỉ gồm 4 thao tác đơn giản:

1. **Khởi tạo dự án:** Truy cập <https://ai2.appinventor.mit.edu/>, đăng nhập bằng tài khoản Google → chọn **Projects → Start new project** → đặt tên `GiaiPhuongTrinhBacNhat` → nhấn **OK**.
2. **Tạo bổ sung màn hình:** Mặc định hệ thống có sẵn `Screen1`. Nhấn nút **Add Screen...** trên thanh công cụ để tạo thêm hai màn hình đặt tên là `Screen_TacGia` và `Screen_GiaiToan`.
3. **Kéo – thả linh kiện và đổi tên (`Rename`):** Đặt tên theo tiền tố chuẩn (`va` cho *VerticalArrangement*, `ha` cho *HorizontalArrangement*, `lbl` cho *Label*, `txt` cho *TextBox*, `btn` cho *Button*) giúp việc ghép khối ở bước sau cực kỳ trực quan.

*Bảng 2.1. Bảng thiết kế các thành phần giao diện của cả 3 màn hình*

| Màn hình | Thành phần chính | Loại Component | Vai trò và thuộc tính nổi bật |
| :--- | :--- | :--- | :--- |
| **`Screen1`** *(Màn hình 1)* | `vaHeader`, `lblAppTitle`, `lblSubTitle` | `VerticalArrangement`, `Label` | Thanh tiêu đề nền xanh dương (`#1E40AF`), chữ trắng in đậm, căn giữa. |
| | `vaCardBaiToan`, `lblTieuDeBaiToan`, `lblCongThuc`, `lblMoTaBaiToan` | `VerticalArrangement`, `Label` | Thẻ thông báo bài toán `ax + b = 0` trên nền trắng (`Width = 90%`), trình bày 3 trường hợp nghiệm. |
| | `btnVaoGiaiToan` | `Button` | Nút bo tròn (`Shape = Rounded`), nền `#2563EB`, mở màn hình giải toán. |
| | `btnXemTacGia` | `Button` | Nút bo tròn, nền `#0F766E`, mở màn hình thông tin tác giả. |
| **`Screen_TacGia`** *(Màn hình 2)* | `vaHeaderTG`, `lblHeaderTG` | `VerticalArrangement`, `Label` | Tiêu đề *"THÔNG TIN TÁC GIẢ"* nền xanh ngọc (`#0F766E`). |
| | `vaCardTacGia`, `lblInfoTacGia` | `VerticalArrangement`, `Label` | Hiển thị đầy đủ Họ tên, Lớp, MSSV, Trường, Email, GitHub và mô tả bài tập. |
| | `btnQuayLai` | `Button` | Nút bo tròn màu xám đậm (`#475569`) quay về trang chủ. |
| **`Screen_GiaiToan`** *(Màn hình 3)* | `vaInput`, `lblNhapA`, `txtA`, `lblNhapB`, `txtB` | `VerticalArrangement`, `Label`, `TextBox` | Khu vực nhập liệu cho hệ số `a` và `b` (có gợi ý `Hint`, hỗ trợ nhập số âm và số thập phân). |
| | `haButtons`, `btnGiai`, `btnLamMoi` | `HorizontalArrangement`, `Button` | Hàng ngang chứa nút **GIẢI TOÁN** (`#2563EB`) và nút **LÀM MỚI** (`#D97706`). |
| | `vaOutput`, `lblTieuDeKQ`, `lblKetQua` | `VerticalArrangement`, `Label` | Khung hiển thị kết quả đầu ra trên nền xanh nhạt (`#ECFDF5`). |
| | `btnQuayLai` | `Button` | Nút quay lại màn hình chính (`Screen1`). |

![Hình 2.2. Giao diện thiết kế toàn màn hình dự án GiaiPhuongTrinhBacNhat trên MIT App Inventor](images/mit-designer.jpg)

*Hình 2.2. Ảnh chụp toàn màn hình giao diện thiết kế (Designer) dự án `GiaiPhuongTrinhBacNhat` trên MIT App Inventor*

### 2.3. Hướng dẫn lập trình khối lệnh (Chế độ Blocks)

Chuyển sang tab **Blocks** ở góc trên bên phải để lắp ghép logic cho từng màn hình. Nhờ cấu trúc tiếng Anh gần gũi, ngay cả người chưa biết lập trình cũng có thể đọc hiểu ngay lập tức:

#### a) Màn hình 1 (`Screen1`) — Điều hướng sang 2 màn hình chức năng
```text
when btnVaoGiaiToan.Click
do
    open another screen (screenName: "Screen_GiaiToan")

when btnXemTacGia.Click
do
    open another screen (screenName: "Screen_TacGia")
```

#### b) Màn hình 2 (`Screen_TacGia`) — Đóng màn hình phụ để trở về trang chủ
```text
when btnQuayLai.Click
do
    close screen
```
*(Ghi chú kỹ thuật: Sử dụng khối `close screen` thay vì gọi lại `open another screen "Screen1"` giúp tránh tình trạng chồng lặp nhiều màn hình trong bộ nhớ RAM của thiết bị Android.)*

#### c) Màn hình 3 (`Screen_GiaiToan`) — Kiểm tra dữ liệu và biện luận phương trình
```text
when btnGiai.Click
do
    if (is empty? trim(txtA.Text)) or (is empty? trim(txtB.Text))
    then
        set lblKetQua.Text to "⚠️ Vui lòng nhập đầy đủ cả hai hệ số a và b!"
    else if (not is a number? trim(txtA.Text)) or (not is a number? trim(txtB.Text))
    then
        set lblKetQua.Text to "❌ Lỗi: Hệ số a và b phải là số hợp lệ (ví dụ: 2, -5, 3.5)."
    else
        if trim(txtA.Text) = 0
        then
            if trim(txtB.Text) = 0
            then set lblKetQua.Text to "ℹ️ Phương trình: 0x + 0 = 0\nKết luận: Phương trình có VÔ SỐ NGHIỆM (đúng với mọi x)."
            else set lblKetQua.Text to join("ℹ️ Phương trình: 0x + (", trim(txtB.Text), ") = 0\nKết luận: Phương trình VÔ NGHIỆM.")
        else
            set lblKetQua.Text to join(
                "✅ Phương trình: ", trim(txtA.Text), "x + (", trim(txtB.Text), ") = 0\nNghiệm duy nhất: x = -b / a = ",
                format as decimal( (-trim(txtB.Text)) / trim(txtA.Text), 4 )
            )

when btnLamMoi.Click
do
    set txtA.Text to ""
    set txtB.Text to ""
    set lblKetQua.Text to "Kết quả sẽ hiển thị tại đây sau khi bấm GIẢI TOÁN..."

when btnQuayLai.Click
do
    close screen
```

### 2.4. Xuất mã nguồn và biên dịch ứng dụng
- **Lưu tệp dự án nguồn (`.aia`):** Chọn **Projects → Export selected project (.aia) to my computer** để tải tệp [`GiaiPhuongTrinhBacNhat.aia`](app/GiaiPhuongTrinhBacNhat.aia).
- **Biên dịch ra ứng dụng Android (`.apk` và mã QR):** Chọn **Build → Android App (.apk)**. Sau khoảng 20–40 giây biên dịch trên máy chủ MIT, màn hình hiển thị đồng thời **một mã QR** và nút **Download .apk now**.

---

## CHƯƠNG 3. KẾT QUẢ BIÊN DỊCH (APK, QR) VÀ QUY TRÌNH CÀI ĐẶT

### 3.1. Vai trò và công dụng của tệp APK
Tệp `GiaiPhuongTrinhBacNhat.apk` thu được sau khi biên dịch là gói cài đặt độc lập cho hệ điều hành Android (tương tự tệp `.exe`/`.msi` trên Windows). Tệp này được sử dụng cho các mục đích sau:
1. **Cài đặt trực tiếp lên điện thoại Android thật** để chạy độc lập như các ứng dụng thương mại, không cần kết nối lại với trình duyệt hay ứng dụng MIT AI2 Companion.
2. **Cài đặt vào máy ảo giả lập Android trên máy tính** phục vụ việc kiểm thử giao diện, chạy mô phỏng và trình chiếu báo cáo.
3. **Lưu trữ phiên bản và chia sẻ** cho giảng viên hoặc người dùng khác tải về cài đặt (qua Google Drive, Zalo hoặc mục GitHub Releases).

### 3.2. Vai trò và phân loại mã QR trong MIT App Inventor
Trong MIT App Inventor tồn tại hai loại mã QR với mục đích hoàn toàn khác nhau:

![Hình 3.1. Kết quả biên dịch file APK và mã QR trên MIT App Inventor](images/mit-build-apk-qr.jpg)

*Hình 3.1. Ảnh chụp toàn màn hình hộp thoại kết quả biên dịch tệp `.apk` và mã QR tải ứng dụng trên MIT App Inventor*

*Bảng 3.1. Phân biệt mã QR khi Build APK và mã QR khi Connect AI Companion*

| Tiêu chí | Mã QR khi `Build → Android App (.apk)` | Mã QR khi `Connect → AI Companion` |
| :--- | :--- | :--- |
| **Bản chất** | Chứa đường dẫn URL trỏ tới tệp `.apk` vừa biên dịch trên máy chủ MIT. | Chứa mã phiên kết nối trực tiếp giữa trình duyệt máy tính và ứng dụng *MIT AI2 Companion* trên điện thoại. |
| **Công dụng** | Dùng điện thoại Android quét để **tải về và cài đặt ứng dụng độc lập** mà không cần cắm cáp USB hay truyền tệp thủ công. | Dùng để **xem trước trực tiếp (live preview)** trong lúc đang thiết kế; mọi thay đổi trên web cập nhật tức thì trên điện thoại. |
| **Thời hạn sử dụng** | **Khoảng 2 giờ** (sau 2 giờ liên kết tạm hết hạn; cần tải sẵn tệp `.apk` về máy tính để lưu lâu dài). | Chỉ duy trì trong phiên thiết kế hiện tại khi hai thiết bị còn kết nối. |

### 3.3. Cài đặt ứng dụng trên phần mềm giả lập Android (Máy ảo)
Để mô phỏng và chạy tệp `.apk` trên máy tính Windows, có thể sử dụng các phần mềm giả lập phổ biến như **LDPlayer 9**, **BlueStacks 5** hoặc **Android Studio Emulator (AVD)**:

1. **Bước 1 — Cài đặt phần mềm giả lập:** Tải và cài đặt LDPlayer 9 (<https://www.ldplayer.net/>) hoặc BlueStacks 5 (<https://www.bluestacks.com/>) trên Windows, sau đó khởi động máy ảo Android.
2. **Bước 2 — Cài tệp `.apk` vào máy ảo** (chọn một trong ba cách):
   - *Cách 1 (Kéo – thả trực tiếp):* Giữ chuột kéo tệp `GiaiPhuongTrinhBacNhat.apk` từ Windows Explorer thả thẳng vào màn hình máy ảo; hệ thống sẽ tự động cài đặt trong vài giây.
   - *Cách 2 (Công cụ Install APK):* Nhấn biểu tượng **APK** trên thanh công cụ bên phải máy ảo (`Ctrl + 3` ở LDPlayer hoặc `Ctrl + Shift + B` ở BlueStacks) và chọn tệp `.apk`.
   - *Cách 3 (Dòng lệnh ADB với Android Studio Emulator):* Chạy lệnh `adb install GiaiPhuongTrinhBacNhat.apk`.
3. **Bước 3 — Chạy thử:** Mở biểu tượng ứng dụng **GiaiPTBacNhat** trên màn hình chính máy ảo để tương tác.

### 3.4. Cài đặt ứng dụng trên điện thoại Android thật
1. **Bước 1 — Tải tệp `.apk` về điện thoại:** Quét trực tiếp mã QR ngay sau khi hoàn tất lệnh `Build → Android App (.apk)` trên MIT App Inventor, hoặc sao chép tệp `.apk` từ máy tính sang điện thoại qua cáp USB / Google Drive / Zalo.
2. **Bước 2 — Cấp quyền cài đặt ngoài Google Play:** Mở tệp `GiaiPhuongTrinhBacNhat.apk` trong thư mục *Tải xuống (Downloads)*. Khi hệ thống yêu cầu cấp quyền, chọn **Cài đặt (Settings) → Cho phép từ nguồn này (Allow from this source)**.
3. **Bước 3 — Xác nhận cài đặt:** Nhấn **Cài đặt (Install)**. Nếu Google Play Protect hiện cảnh báo ứng dụng tự biên dịch chưa phát hành trên CH Play, chọn **Chi tiết khác (More details) → Vẫn cài đặt (Install anyway)**. Sau khi cài đặt hoàn tất, nhấn **Mở (Open)** để sử dụng.

---

## CHƯƠNG 4. KẾT QUẢ THỰC NGHIỆM, KIỂM THỬ VÀ ĐÁNH GIÁ

### 4.1. Minh chứng giao diện ứng dụng chạy thực tế trên điện thoại Android

Ứng dụng được xuất từ tệp dự án [`app/GiaiPhuongTrinhBacNhat.aia`](app/GiaiPhuongTrinhBacNhat.aia), biên dịch sang tệp `.apk` trên MIT App Inventor và cài đặt thành công trên điện thoại Android thật. Kết quả hiển thị trực quan của cả 3 màn hình được ghi nhận như sau:

![Hình 4.1. Tổng quan 3 màn hình ứng dụng chạy thực tế trên điện thoại Android](images/android-3-man-hinh.png)

*Hình 4.1. Ảnh tổng hợp 3 màn hình ứng dụng `GiaiPTBacNhat` chạy thực tế trên điện thoại Android (trái sang phải: `Screen1` – Trang chủ, `Screen_TacGia` – Thông tin tác giả, `Screen_GiaiToan` – Kiểm thử thực tế `a = 3`, `b = -9` cho kết quả `x = 3.0000`)*

<details>
<summary>Xem riêng từng ảnh chụp độ phân giải đầy đủ của 3 màn hình</summary>

| Màn hình 1 (`Screen1`) | Màn hình 2 (`Screen_TacGia`) | Màn hình 3 (`Screen_GiaiToan`) |
| :---: | :---: | :---: |
| <img src="images/screen1-trang-chu.jpg" width="245" alt="Màn hình 1 Trang chủ" /> | <img src="images/screen2-tac-gia.jpg" width="245" alt="Màn hình 2 Thông tin tác giả" /> | <img src="images/screen3-giai-toan.jpg" width="245" alt="Màn hình 3 Giải toán" /> |

</details>

### 4.2. Kịch bản tương tác và kết quả kiểm thử

Sau khi cài đặt thành công, tiến hành tương tác trực tiếp qua các thao tác chuyển màn hình, nhập các bộ hệ số biên và dữ liệu ngoại lệ để kiểm chứng tính ổn định của ứng dụng.

*Bảng 4.1. Tổng hợp kết quả kiểm thử các tình huống sử dụng (Test Cases)*

| Mã TC | Chức năng / Tình huống kiểm thử | Dữ liệu đầu vào (Input) | Kết quả kỳ vọng (Expected Output) | Kết quả thực tế ghi nhận | Trạng thái |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **TC01** | Chuyển từ `Screen1` sang `Screen_TacGia` và quay lại | Bấm nút **XEM THÔNG TIN TÁC GIẢ** → **QUAY LẠI** | Hiển thị đúng thông tin tác giả (Thành – K59KMT – K235480106066) và trở về `Screen1` | Chuyển trang mượt, đúng nội dung *(Hình 4.1)* | **Đạt** |
| **TC02** | Chuyển từ `Screen1` sang `Screen_GiaiToan` | Bấm nút **VÀO GIẢI TOÁN** | Mở giao diện nhập liệu `txtA`, `txtB`, nút giải và khung output | Mở đúng giao diện yêu cầu | **Đạt** |
| **TC03** | Giải nghiệm nguyên dương *(đã chụp minh chứng)* | `a = 3`, `b = -9` | `✅ Phương trình: 3x + (-9) = 0` → `x = 3.0000` | Hiển thị chính xác `x = 3.0000` *(Hình 4.1)* | **Đạt** |
| **TC04** | Giải nghiệm nguyên âm | `a = 4`, `b = 8` | `✅ Phương trình: 4x + (8) = 0` → `x = -2.0000` | Hiển thị chính xác `x = -2.0000` | **Đạt** |
| **TC05** | Giải nghiệm thập phân vô hạn tuần hoàn | `a = 3`, `b = 5` | `✅ Phương trình: 3x + (5) = 0` → `x = -1.6667` | Làm tròn chuẩn 4 chữ số thập phân (`-1.6667`) | **Đạt** |
| **TC06** | Trường hợp đặc biệt: Vô nghiệm | `a = 0`, `b = 7` | `ℹ️ Phương trình: 0x + (7) = 0` → `VÔ NGHIỆM` | Xử lý an toàn, không lỗi chia cho 0 | **Đạt** |
| **TC07** | Trường hợp đặc biệt: Vô số nghiệm | `a = 0`, `b = 0` | `ℹ️ Phương trình: 0x + 0 = 0` → `VÔ SỐ NGHIỆM` | Kết luận chính xác | **Đạt** |
| **TC08** | Kiểm tra ngoại lệ: Bỏ trống ô nhập | `a = ""`, `b = "4"` | Cảnh báo yêu cầu nhập đầy đủ cả hai hệ số `a` và `b` | Hiện cảnh báo đúng, không văng ứng dụng | **Đạt** |
| **TC09** | Kiểm tra ngoại lệ: Nhập ký tự không phải số | `a = "abc"`, `b = "2"` | Thông báo lỗi dữ liệu đầu vào không phải số hợp lệ | Bắt lỗi chính xác, không văng ứng dụng | **Đạt** |
| **TC10** | Nút xóa nhanh dữ liệu (**LÀM MỚI**) | Đang có giá trị trong `txtA`, `txtB` | Xóa trống hai ô nhập và khôi phục dòng nhắc kết quả mặc định | Hoạt động đúng yêu cầu | **Đạt** |

### 4.3. Đánh giá thành quả và hướng phát triển
- **Ưu điểm đạt được:**
  - Hoàn thiện 100% các hạng mục đề bài yêu cầu với tỷ lệ kiểm thử đạt **10/10 Test Cases**.
  - Giao diện chạy trên điện thoại Android thật hiển thị sắc nét, bố cục dạng thẻ rõ ràng, màu sắc tương phản tốt, cỡ chữ và nút bấm lớn thuận tiện cho thao tác cảm ứng.
  - Đã xử lý đầy đủ các trường hợp biên (chia cho 0, nhập thiếu, nhập sai định dạng, khoảng trắng thừa) và tối ưu bộ nhớ khi chuyển màn hình bằng `close screen`.
- **Hạn chế nhỏ và hướng mở rộng:**
  - Hiện tại kết quả luôn hiển thị 4 chữ số thập phân (ví dụ `3.0000`) và giữ dấu ngoặc cho hệ số âm (`3x + (-9) = 0`).
  - Trong các phiên bản tiếp theo, ứng dụng có thể cải tiến rút gọn cách hiển thị biểu thức, bổ sung màn hình giải phương trình bậc hai $ax^2 + bx + c = 0$ và tích hợp `TinyDB` để lưu lại lịch sử các bài toán đã giải.

---

## CHƯƠNG 5. TỔ CHỨC MÃ NGUỒN VÀ ĐƯA DỰ ÁN LÊN GITHUB

### 5.1. Cấu trúc kho lưu trữ dự án
Toàn bộ báo cáo, tệp nguồn MIT App Inventor, ảnh chụp minh chứng và bản mô phỏng tương tác trên trình duyệt được tổ chức khoa học như sau:

```text
btapp1/
├── README.md                                  # Báo cáo tổng hợp chính thức
├── app/
│   ├── GiaiPhuongTrinhBacNhat.aia             # Tệp dự án MIT App Inventor chuẩn (Import trực tiếp)
│   └── source_extracted/                      # Mã nguồn giải nén (.scm, .bky, project.properties)
├── docs/
│   ├── 01-gioi-thieu-mit-app-inventor.md      # Phụ lục 1: Chi tiết tìm hiểu MIT App Inventor
│   ├── 02-huong-dan-tao-app-3-man-hinh.md     # Phụ lục 2: Hướng dẫn chi tiết Designer & Blocks
│   ├── 03-apk-qr-va-cai-dat.md                # Phụ lục 3: Hướng dẫn APK, QR, máy ảo & Android thật
│   └── 04-kiem-thu-va-danh-gia.md             # Phụ lục 4: Chi tiết kiểm thử & đánh giá thành quả
├── images/
│   ├── mit-designer.jpg                       # Ảnh toàn màn hình giao diện thiết kế MIT App Inventor
│   ├── mit-build-apk-qr.jpg                   # Ảnh toàn màn hình kết quả Build APK & mã QR
│   ├── android-3-man-hinh.png                 # Ảnh ghép 3 màn hình chạy thực tế trên điện thoại Android
│   ├── screen1-trang-chu.jpg                  # Ảnh minh chứng Màn hình 1 trên Android thật
│   ├── screen2-tac-gia.jpg                    # Ảnh minh chứng Màn hình 2 trên Android thật
│   └── screen3-giai-toan.jpg                  # Ảnh minh chứng Màn hình 3 trên Android thật
└── demo/
    └── index.html                             # Bản mô phỏng tương tác 3 màn hình trên trình duyệt web
```

### 5.2. Quy trình sử dụng Git (Commit & Push)
Các thao tác khởi tạo kho lưu trữ cục bộ, đóng gói thay đổi và đồng bộ lên GitHub được thực hiện bằng công cụ dòng lệnh **Git**:

```bash
# 1. Khởi tạo kho lưu trữ Git và thiết lập nhánh chính main
git init
git branch -M main

# 2. Kết nối tới kho lưu trữ từ xa trên GitHub
git remote add origin https://github.com/k235480106066-bot/btapp1.git

# 3. Đưa toàn bộ tệp dự án vào vùng chuẩn bị (staging) và tạo commit
git add .
git commit -m "Hoan thanh bao cao va ung dung MIT App Inventor 3 man hinh"

# 4. Đẩy mã nguồn lên GitHub
git push -u origin main
```

---

## KẾT LUẬN

Qua bài tập về nhà này, em đã nắm vững nguyên lý hoạt động của nền tảng **MIT App Inventor**, hiểu rõ quy trình từ thiết kế giao diện (`Designer`), xây dựng thuật toán bằng khối lệnh (`Blocks`), biên dịch ra tệp cài đặt `.apk` và mã QR, cho tới cài đặt kiểm thử thực tế trên điện thoại Android thật cũng như quản lý mã nguồn bằng **Git/GitHub**.

Thực nghiệm cho thấy MIT App Inventor là công cụ cực kỳ trực quan, dễ tiếp cận và hiệu quả cao để hiện thực hóa nhanh các ý tưởng ứng dụng di động cơ bản. Ứng dụng **Giải phương trình bậc nhất 3 màn hình** đã hoạt động ổn định, chính xác trên thiết bị thực tế và đáp ứng trọn vẹn toàn bộ yêu cầu của đề bài.

---


