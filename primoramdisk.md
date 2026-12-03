```markdown
# Hướng dẫn cấu hình Ramdisk với Primo Ramdisk (Tối ưu Windows TEMP & Browser Cache)

Guide này giúp cấu hình Ramdisk để tăng tốc độ đọc/ghi, bảo vệ ổ cứng SSD và giải phóng dung lượng rác bằng cách chuyển `TEMP` và bộ nhớ `Cache` trình duyệt sang ổ ảo chạy hoàn toàn trên RAM.

---

## Bước 1: Tạo ổ Ramdisk trong Primo Ramdisk

1. Mở **Primo Ramdisk**, bấm biểu tượng **Create a new disk** (dấu cộng màu xanh ở góc trên bên trái) → chọn **Create a new disk with custom settings** → bấm **Next**.

### 1. Basic Settings
* **Disk Size:** Nhập `4096` (4 GB) hoặc `2048` (2 GB). *(Với máy dung lượng RAM lớn, bạn hoàn toàn có thể đặt 8 GB).*
* **Disk Type:** Chọn **SCSI Disk** (tương thích tốt nhất với Windows Temp và các trình cài đặt phần mềm).
* **Drive Letter:** Chọn ký tự ở cuối bảng chữ cái như `R:` hoặc `Z:` để không bị trùng khi cắm USB/ổ cứng ngoài.
* **Startup:** Chọn **One-time disk** (nếu chỉ muốn dùng tạm) hoặc giữ mặc định **Auto-create at Windows startup** để mỗi lần bật máy ổ `R:` tự có sẵn → bấm **Next**.

### 2. Memory Settings
* **Dynamic Memory Management (DMM):** Tích chọn **Bật** để Primo chỉ chiếm đúng lượng RAM thực tế đang chứa rác, không khóa cứng dung lượng ngay từ lúc mới bật máy.
* **Compact Mode:** Tích thêm (nếu có) để tối ưu thu hồi RAM → bấm **Next**.

### 3. File System Settings
* **File System:** Chọn **NTFS**.
* **Custom Folders:** Tích chọn **Create custom folders automatically** → bấm nút **Add** và thêm sẵn 2 thư mục: `TEMP` và `BrowserCache` (vì ổ sẽ tự xóa sạch mỗi lần tắt máy nên cần Primo tự tạo lại 2 thư mục này lúc khởi động) → bấm **Next**.

### 4. Image File Settings
* **Image File:** **Bỏ tích** ô **Enable associated image file** (Tắt) để không lưu ảnh ra ổ cứng — toàn bộ rác sẽ tự bay sạch mỗi lần tắt máy.

👉 Bấm **Next** → **Finish**.

> **Kiểm tra:** Mở **This PC**, thấy xuất hiện ổ đĩa mới `R:` dung lượng đã cấu hình và bên trong có sẵn 2 thư mục `TEMP` và `BrowserCache`.

---

## Bước 2: Chuyển Windows TEMP / TMP sang ổ Ramdisk

Bạn có thể dùng công cụ tích hợp sẵn của Primo Ramdisk (nhanh hơn chỉnh thủ công trong Windows):

1. Trên thanh công cụ của Primo Ramdisk, bấm vào biểu tượng **Utilities** (hình cờ lê / bảng vẽ) → chọn **Change Windows TEMP/TMP Environment Variables**.
2. Ở ô **New Value**, nhập `R:\TEMP` (khớp với ký tự ổ bạn vừa tạo).
3. Tích chọn áp dụng cho cả **User Variables** và **System Variables** → bấm **Change** → **Yes** → **OK**.

> **Kiểm tra:** Nhấn `Win + R`, gõ `%temp%` và nhấn `Enter`. Nếu cửa sổ Explorer mở thẳng vào `R:\TEMP` là đã chuyển thành công.

---

## Bước 3: Chuyển Cache trình duyệt sang ổ Ramdisk

### 1. Google Chrome / Microsoft Edge / Brave (Nhân Chromium)
1. Chuột phải vào biểu tượng Shortcut của trình duyệt ngoài Desktop (hoặc thanh Taskbar) → chọn **Properties**.
2. Ở ô **Target**, kéo con trỏ ra cuối dòng, gõ thêm **1 dấu cách** rồi dán đoạn sau vào:
   ```plaintext
   --disk-cache-dir="R:\BrowserCache"
   ```
   *(Ví dụ hoàn chỉnh: `"C:\Program Files\Google\Chrome\Application\chrome.exe" --disk-cache-dir="R:\BrowserCache"`)*
3. Bấm **Apply** → **OK**, sau đó tắt hẳn trình duyệt và mở lại bằng chính Shortcut đó.

> **Kiểm tra:** Lướt vài trang web rồi mở thư mục `R:\BrowserCache`, thấy phát sinh các thư mục con `Cache\Cache_Data` là thành công.

### 2. Firefox
1. Gõ `about:config` lên thanh địa chỉ → bấm **Accept the Risk and Continue**.
2. Gõ `browser.cache.disk.parent_directory` vào ô tìm kiếm.
3. Chọn kiểu **String**, bấm dấu **+** và nhập giá trị `R:\BrowserCache` → khởi động lại Firefox.

---

> 💡 **Lưu ý nhỏ:** 
> Vì bạn đã tắt tính năng Image File, nên nếu cài đặt phần mềm nặng hoặc giải nén file lớn hơn dung lượng ổ `R:` vào thư mục `%temp%`, ổ `R:` có thể báo đầy. Bạn có thể chủ động tăng dung lượng trần của ổ `R:` lên mức thoải mái mà không lo tốn RAM nhờ đã bật tính năng **DMM (Dynamic Memory Management)**.
```
