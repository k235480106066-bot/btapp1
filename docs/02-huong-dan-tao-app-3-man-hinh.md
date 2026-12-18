# Phần 2: Hướng Dẫn Chi Tiết Tạo Ứng Dụng 3 Màn Hình (Giải Phương Trình Bậc Nhất)

Hướng dẫn này được viết theo kiểu **cầm tay chỉ việc** để bất kỳ ai mới mở MIT App Inventor lần đầu cũng có thể làm theo từ đầu đến cuối trong khoảng **10–15 phút**.

> **Mẹo tiết kiệm thời gian:** Nếu bạn muốn mở sẵn toàn bộ 3 màn hình và khối lệnh để đối chiếu trực tiếp, chỉ cần tải tệp [`../app/GiaiPhuongTrinhBacNhat.aia`](../app/GiaiPhuongTrinhBacNhat.aia) và vào **Projects → Import project (.aia) from my computer** trên <https://ai2.appinventor.mit.edu/>.

---

## Bài toán lựa chọn
- **Tên bài toán:** Giải phương trình bậc nhất một ẩn $ax + b = 0$.
- **Lý do chọn:** Siêu dễ hiểu, công thức ngắn gọn, nhưng vẫn thể hiện đầy đủ tư duy lập trình tốt:
  - Nhập dữ liệu đầu vào (`a`, `b`)
  - Kiểm tra dữ liệu hợp lệ (không bỏ trống, phải là số)
  - Rẽ nhánh điều kiện (`if - else if - else`) cho đủ 3 trường hợp nghiệm:
    1. $a = 0, b = 0 \Rightarrow$ Phương trình có **vô số nghiệm**
    2. $a = 0, b \neq 0 \Rightarrow$ Phương trình **vô nghiệm**
    3. $a \neq 0 \Rightarrow$ Phương trình có nghiệm duy nhất $x = -b / a$ (làm tròn 4 chữ số thập phân)

---

## Tổng quan 3 màn hình

| Tên Screen trong MIT App Inventor | Vai trò | Thành phần chính |
| :--- | :--- | :--- |
| `Screen1` | Màn hình 1: Thông báo bài toán & điều hướng | Tiêu đề, khung mô tả bài toán `ax + b = 0`, 2 nút bấm (`btnVaoGiaiToan`, `btnXemTacGia`) |
| `Screen_TacGia` | Màn hình 2: Thông báo thông tin tác giả | Tiêu đề, khung thông tin sinh viên thực hiện, nút quay lại (`btnQuayLai`) |
| `Screen_GiaiToan` | Màn hình 3: Nhập input, nút giải, hiển thị output | 2 ô nhập `txtA`, `txtB`; nút `btnGiai`, `btnLamMoi`; khung output `lblKetQua`; nút `btnQuayLai` |

---

## Bước 1: Thiết kế & Lập trình Màn hình 1 (`Screen1`)

### 1.1. Thiết kế ở tab `Designer`
Chọn `Screen1` và đặt:
- `AlignHorizontal`: `Center : 3`
- `BackgroundColor`: `#F1F5F9` (xám sáng nhẹ)
- `Scrollable`: `True`
- `Title`: `Giải Phương Trình Bậc Nhất`

Kéo lần lượt các thành phần sau vào màn hình (đổi tên bằng nút **Rename** để sang tab Blocks dễ nhìn):

| Tên Component | Loại | Thuộc tính chính |
| :--- | :--- | :--- |
| `vaHeader` | `VerticalArrangement` | `Width = Fill parent`, `Height = 120px`, `BackgroundColor = #1E40AF`, căn giữa |
| └─ `lblAppTitle` | `Label` | `Text = "GIẢI PHƯƠNG TRÌNH BẬC NHẤT"`, `FontBold = True`, `FontSize = 22`, chữ trắng |
| └─ `lblSubTitle` | `Label` | `Text = "Ứng dụng tạo bằng MIT App Inventor"`, `FontSize = 15`, màu `#DBEAFE` |
| `vaCardBaiToan` | `VerticalArrangement` | `Width = 90%`, `BackgroundColor = White` |
| └─ `lblTieuDeBaiToan` | `Label` | `Text = "THÔNG BÁO BÀI TOÁN"`, `FontBold = True`, `FontSize = 18` |
| └─ `lblCongThuc` | `Label` | `Text = "ax + b = 0"`, `FontBold = True`, `FontSize = 24`, màu xanh `#2563EB` |
| └─ `lblMoTaBaiToan` | `Label` | Mô tả ngắn gọn quy tắc biện luận 3 trường hợp |
| `btnVaoGiaiToan` | `Button` | `Text = "VÀO GIẢI TOÁN"`, `Width = 85%`, `Height = 56px`, `Shape = Rounded`, nền `#2563EB`, chữ trắng |
| `btnXemTacGia` | `Button` | `Text = "XEM THÔNG TIN TÁC GIẢ"`, `Width = 85%`, `Height = 56px`, `Shape = Rounded`, nền `#0F766E`, chữ trắng |

### 1.2. Lập trình ở tab `Blocks` (`Screen1`)
Chỉ mất đúng **30 giây** với 2 khối chuyển màn hình:

```text
when btnVaoGiaiToan.Click
do
    open another screen
        screenName: "Screen_GiaiToan"

when btnXemTacGia.Click
do
    open another screen
        screenName: "Screen_TacGia"
```

---

## Bước 2: Thiết kế & Lập trình Màn hình 2 (`Screen_TacGia`)

Bấm nút **Add Screen...** trên thanh công cụ → đặt tên `Screen_TacGia` → bấm **OK**.

### 2.1. Thiết kế ở tab `Designer`
| Tên Component | Loại | Thuộc tính chính |
| :--- | :--- | :--- |
| `vaHeaderTG` | `VerticalArrangement` | `Width = Fill parent`, `Height = 100px`, nền `#0F766E`, căn giữa |
| └─ `lblHeaderTG` | `Label` | `Text = "THÔNG TIN TÁC GIẢ"`, `FontBold = True`, `FontSize = 22`, chữ trắng |
| `vaCardTacGia` | `VerticalArrangement` | `Width = 90%`, nền trắng |
| └─ `lblInfoTacGia` | `Label` | Nội dung thông tin: Họ tên (Thành), Lớp (K59KMT), MSSV (K235480106066), Trường (TNUT), Email, GitHub |
| `btnQuayLai` | `Button` | `Text = "QUAY LẠI MÀN HÌNH CHÍNH"`, `Width = 85%`, `Height = 52px`, `Shape = Rounded`, nền `#475569`, chữ trắng |

### 2.2. Lập trình ở tab `Blocks` (`Screen_TacGia`)
```text
when btnQuayLai.Click
do
    close screen
```

---

## Bước 3: Thiết kế & Lập trình Màn hình 3 (`Screen_GiaiToan`)

Bấm nút **Add Screen...** → đặt tên `Screen_GiaiToan` → bấm **OK**.

### 3.1. Thiết kế ở tab `Designer`
| Tên Component | Loại | Thuộc tính chính |
| :--- | :--- | :--- |
| `vaHeaderGT` | `VerticalArrangement` | `Width = Fill parent`, `Height = 96px`, nền `#1E40AF`, chứa `lblHeaderGT` (`"GIẢI PHƯƠNG TRÌNH ax + b = 0"`) |
| `vaInput` | `VerticalArrangement` | `Width = 90%`, nền trắng |
| └─ `lblNhapA` | `Label` | `Text = "Nhập hệ số a:"`, `FontBold = True` |
| └─ `txtA` | `TextBox` | `Width = Fill parent`, `Hint = "Ví dụ: 2 hoặc -3.5"` *(để `NumbersOnly = False` để nhập dễ cả dấu `-` và dấu `.` trên mọi bàn phím Android)* |
| └─ `lblNhapB` | `Label` | `Text = "Nhập hệ số b:"`, `FontBold = True` |
| └─ `txtB` | `TextBox` | `Width = Fill parent`, `Hint = "Ví dụ: -6 hoặc 10"` |
| `haButtons` | `HorizontalArrangement` | `Width = 90%`, căn giữa |
| └─ `btnGiai` | `Button` | `Text = "GIẢI TOÁN"`, `Width = 58%`, `Height = 52px`, `Shape = Rounded`, nền `#2563EB` |
| └─ `btnLamMoi` | `Button` | `Text = "LÀM MỚI"`, `Width = 32%`, `Height = 52px`, `Shape = Rounded`, nền `#D97706` |
| `vaOutput` | `VerticalArrangement` | `Width = 90%`, nền `#ECFDF5` (xanh ngọc nhạt dễ phân biệt vùng kết quả) |
| └─ `lblTieuDeKQ` | `Label` | `Text = "KẾT QUẢ (OUTPUT):"`, `FontBold = True`, màu `#065F46` |
| └─ `lblKetQua` | `Label` | `Text = "Kết quả sẽ hiển thị tại đây sau khi bấm GIẢI TOÁN..."`, `Width = Fill parent` |
| `btnQuayLai` | `Button` | `Text = "QUAY LẠI MÀN HÌNH CHÍNH"`, `Width = 90%`, `Height = 50px`, `Shape = Rounded`, nền `#475569` |

### 3.2. Lập trình ở tab `Blocks` (`Screen_GiaiToan`)

#### Cụm 1: Sự kiện bấm nút `btnGiai`
```text
when btnGiai.Click
do
    if (is empty? (trim txtA.Text)) or (is empty? (trim txtB.Text))
    then
        set lblKetQua.Text to "⚠️ Vui lòng nhập đầy đủ cả hai hệ số a và b!"
    else if (not (is a number? (trim txtA.Text))) or (not (is a number? (trim txtB.Text)))
    then
        set lblKetQua.Text to "❌ Lỗi: Hệ số a và b phải là số hợp lệ (ví dụ: 2, -5, 3.5)."
    else
        if (trim txtA.Text) = 0
        then
            if (trim txtB.Text) = 0
            then
                set lblKetQua.Text to "ℹ️ Phương trình: 0x + 0 = 0\nKết luận: Phương trình có VÔ SỐ NGHIỆM (đúng với mọi x)."
            else
                set lblKetQua.Text to join(
                    "ℹ️ Phương trình: 0x + (",
                    trim txtB.Text,
                    ") = 0\nKết luận: Phương trình VÔ NGHIỆM."
                )
        else
            set lblKetQua.Text to join(
                "✅ Phương trình: ",
                trim txtA.Text,
                "x + (",
                trim txtB.Text,
                ") = 0\nNghiệm duy nhất: x = -b / a = ",
                format as decimal( (neg (trim txtB.Text)) / (trim txtA.Text), 4 )
            )
```

#### Cụm 2: Sự kiện bấm nút `btnLamMoi`
```text
when btnLamMoi.Click
do
    set txtA.Text to ""
    set txtB.Text to ""
    set lblKetQua.Text to "Kết quả sẽ hiển thị tại đây sau khi bấm GIẢI TOÁN..."
```

#### Cụm 3: Sự kiện bấm nút `btnQuayLai`
```text
when btnQuayLai.Click
do
    close screen
```

---

## Ảnh chụp giao diện thiết kế thực tế trên MIT App Inventor

![Giao diện thiết kế trên MIT App Inventor](../images/mit-designer.jpg)

---

## Bước 4: Kiểm thử nhanh & Biên dịch ra APK
1. **Chạy thử trực tiếp bằng điện thoại (không cần build):**
   - Cài ứng dụng **MIT AI2 Companion** từ Google Play trên điện thoại.
   - Trên web MIT App Inventor chọn **Connect → AI Companion** → quét mã QR hiện ra.
2. **Biên dịch ra file cài đặt độc lập (`.apk`) và mã QR tải về:**
   - Chọn **Build → Android App (.apk)**.
   - Chờ server MIT biên dịch khoảng 20–40 giây → tải file `GiaiPhuongTrinhBacNhat.apk` về máy tính hoặc quét mã QR trực tiếp bằng điện thoại Android.
3. **Xuất mã nguồn dự án (`.aia`) để lưu trữ:**
   - Chọn **Projects → Export selected project (.aia) to my computer**.
