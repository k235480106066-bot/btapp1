# Phần 5: Sử Dụng Thành Quả, Tương Tác Giao Diện & Đánh Giá Kết Quả

## 1. Ảnh minh chứng chạy thực tế trên điện thoại Android

| Màn hình 1 (`Screen1`) | Màn hình 2 (`Screen_TacGia`) | Màn hình 3 (`Screen_GiaiToan`) |
| :---: | :---: | :---: |
| <img src="../images/screen1-trang-chu.jpg" width="230" alt="Screen 1 thực tế" /> | <img src="../images/screen2-tac-gia.jpg" width="230" alt="Screen 2 thực tế" /> | <img src="../images/screen3-giai-toan.jpg" width="230" alt="Screen 3 thực tế" /> |

## 2. Quy trình tương tác thực tế với ứng dụng sau khi cài đặt

Sau khi cài đặt ứng dụng `GiaiPTBacNhat` (từ file `.apk` biên dịch bởi MIT App Inventor) lên máy ảo Android và điện thoại Android thật, ta thực hiện lần lượt các bước tương tác với cả 3 màn hình:

1. **Mở ứng dụng (`Screen1`):**
   - Giao diện trang chủ hiển thị rõ tiêu đề *"GIẢI PHƯƠNG TRÌNH BẬC NHẤT"*, khung thẻ thông báo bài toán `ax + b = 0` và 3 quy tắc biện luận.
   - Hiển thị nổi bật 2 nút bấm lớn: **VÀO GIẢI TOÁN** (màu xanh dương) và **XEM THÔNG TIN TÁC GIẢ** (màu xanh ngọc).
2. **Kiểm tra Màn hình 2 (`Screen_TacGia`):**
   - Bấm nút **XEM THÔNG TIN TÁC GIẢ** → ứng dụng chuyển sang màn hình `Screen_TacGia`, hiển thị đầy đủ tên sinh viên (`Thành`), lớp (`K59KMT`), MSSV (`K235480106066`), trường (`TNUT`), email và liên kết GitHub.
   - Bấm nút **QUAY LẠI MÀN HÌNH CHÍNH** → đóng màn hình phụ (`close screen`) và trở về đúng `Screen1`.
3. **Kiểm tra Màn hình 3 (`Screen_GiaiToan`):**
   - Từ `Screen1`, bấm nút **VÀO GIẢI TOÁN** → chuyển sang màn hình `Screen_GiaiToan`.
   - Nhập lần lượt các bộ dữ liệu kiểm thử vào 2 ô **Nhập hệ số a** (`txtA`) và **Nhập hệ số b** (`txtB`), sau đó bấm **GIẢI TOÁN** để đối chiếu phần hiển thị tại khung **KẾT QUẢ (OUTPUT)**.
   - Thử nút **LÀM MỚI** để xóa nhanh dữ liệu cũ và nhập bài toán mới, sau đó thử nút **QUAY LẠI MÀN HÌNH CHÍNH**.

---

## 3. Bảng kết quả kiểm thử chi tiết (Test Cases)

| Mã TC | Tình huống kiểm thử | Input `a` | Input `b` | Output kỳ vọng | Output thực tế nhận về | Đánh giá |
| :---: | :--- | :---: | :---: | :--- | :--- | :---: |
| **TC01** | Nghiệm nguyên dương *(đã chụp ảnh minh chứng)* | `3` | `-9` | `x = -(-9)/3 = 3.0000` | `✅ Phương trình: 3x + (-9) = 0` / `Nghiệm duy nhất: x = -b / a = 3.0000` | **Đạt** |
| **TC02** | Nghiệm nguyên âm | `4` | `8` | `x = -8/4 = -2.0000` | `✅ Phương trình: 4x + (8) = 0` / `Nghiệm duy nhất: x = -b / a = -2.0000` | **Đạt** |
| **TC03** | Nghiệm thập phân vô hạn tuần hoàn | `3` | `5` | `x = -5/3 ≈ -1.6667` | `✅ Phương trình: 3x + (5) = 0` / `Nghiệm duy nhất: x = -b / a = -1.6667` | **Đạt** |
| **TC04** | Hệ số là số thập phân & số âm | `-2.5` | `10` | `x = -10/(-2.5) = 4.0000` | `✅ Phương trình: -2.5x + (10) = 0` / `Nghiệm duy nhất: x = -b / a = 4.0000` | **Đạt** |
| **TC05** | Trường hợp đặc biệt: Vô nghiệm | `0` | `9` | Kết luận phương trình vô nghiệm | `ℹ️ Phương trình: 0x + (9) = 0` / `Kết luận: Phương trình VÔ NGHIỆM.` | **Đạt** |
| **TC06** | Trường hợp đặc biệt: Vô số nghiệm | `0` | `0` | Kết luận phương trình vô số nghiệm | `ℹ️ Phương trình: 0x + 0 = 0` / `Kết luận: Phương trình có VÔ SỐ NGHIỆM (đúng với mọi x).` | **Đạt** |
| **TC07** | Nhập thiếu dữ liệu (để trống `a`) | *(rỗng)* | `5` | Cảnh báo yêu cầu nhập đủ `a` và `b` | `⚠️ Vui lòng nhập đầy đủ cả hai hệ số a và b!` | **Đạt** |
| **TC08** | Nhập sai kiểu dữ liệu (chữ cái) | `abc` | `2` | Thông báo lỗi dữ liệu không hợp lệ | `❌ Lỗi: Hệ số a và b phải là số hợp lệ (ví dụ: 2, -5, 3.5).` | **Đạt** |
| **TC09** | Nhập khoảng trắng thừa ở đầu/cuối | `" 2 "` | `" -10 "` | Tự động cắt khoảng trắng (`trim`) và tính `x = 5.0000` | `✅ Phương trình: 2x + (-10) = 0` / `Nghiệm duy nhất: x = -b / a = 5.0000` | **Đạt** |
| **TC10** | Nút **LÀM MỚI** | `2` | `-6` | Xóa rỗng `txtA`, `txtB`, khôi phục text mặc định của `lblKetQua` | Cả 2 ô trống và `lblKetQua` quay về thông báo ban đầu | **Đạt** |

---

## 4. Đánh giá tổng quan kết quả đạt được

### 4.1. Điểm mạnh
- **Hoàn thiện đúng 100% yêu cầu bài tập:** Có đủ 3 màn hình theo đúng vai trò (`Screen1` thông báo bài toán + 2 nút, `Screen_TacGia` giới thiệu tác giả, `Screen_GiaiToan` nhập input – bấm giải – hiện output).
- **Tính đúng đắn cao (10/10 Test Cases đạt):** Không bị lỗi chia cho 0 (`Division by zero`) khi `a = 0`, không bị văng ứng dụng khi người dùng quên nhập hoặc gõ nhầm ký tự chữ, xử lý tốt khoảng trắng thừa nhờ khối `trim`.
- **Giao diện sạch, hiện đại, dễ dùng:** Dùng bố cục responsive (`Width = -1090` tương ứng 90%), nút bo tròn (`Shape = Rounded`), màu sắc tách bạch rõ ràng giữa phần tiêu đề, phần nhập liệu và phần kết quả.
- **Quản lý bộ nhớ màn hình hợp lý:** Dùng `close screen` ở 2 màn hình phụ giúp ngăn tình trạng mở chồng nhiều `Screen1` gây tốn RAM trên điện thoại thật.

### 4.2. Hạn chế và hướng cải tiến
- **Hạn chế nhỏ:**
  - Số nguyên như `3` vẫn hiển thị kèm 4 số thập phân (`3.0000`) do dùng khối `format as decimal(..., 4)` để đồng nhất độ chính xác cho mọi phép chia.
  - Khi người dùng nhập `b = -6`, chuỗi phương trình hiển thị là `2x + (-6) = 0` thay vì rút gọn dấu thành `2x - 6 = 0`.
- **Hướng nâng cấp trong phiên bản tiếp theo:**
  - Tự động rút gọn dấu `+/-` và ẩn phần `.0000` nếu nghiệm là số nguyên.
  - Bổ sung thêm chế độ **Giải phương trình bậc hai $ax^2 + bx + c = 0$** và tính năng lưu lịch sử các phép tính bằng `TinyDB`.
