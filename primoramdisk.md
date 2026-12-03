Bước 1: Tạo ổ Ramdisk trong Primo Ramdisk
Mở Primo Ramdisk, bấm biểu tượng Create a new disk (dấu cộng màu xanh ở góc trên bên trái) → chọn Create a new disk with custom settings → bấm Next.

Basic Settings:

Disk Size: Nhập 4096 (4 GB) hoặc 2048 (2 GB).

Disk Type: Chọn SCSI Disk (tương thích tốt nhất với Windows Temp và các trình cài đặt phần mềm).

Drive Letter: Chọn một ký tự ở cuối bảng chữ cái như R: hoặc Z: để không bị trùng khi cắm USB/ổ cứng ngoài.

Chọn One-time disk (nếu chỉ muốn dùng tạm) hoặc giữ mặc định Auto-create at Windows startup để mỗi lần bật máy ổ R: tự có sẵn → bấm Next.

Memory Settings:

Tích chọn Dynamic Memory Management (DMM) (Bật) để Primo chỉ chiếm đúng lượng RAM thực tế đang chứa rác, không khóa cứng 4 GB ngay từ lúc mới bật máy.

Tích thêm Compact Mode (nếu có) để tối ưu thu hồi RAM → bấm Next.

File System Settings:

File System: Chọn NTFS.

Tích chọn Create custom folders automatically → bấm nút Add và thêm sẵn 2 thư mục: TEMP và BrowserCache (vì ổ sẽ tự xóa sạch mỗi lần tắt máy nên cần Primo tự tạo lại 2 thư mục này lúc khởi động) → bấm Next.

Image File Settings:

Bỏ tích ô Enable associated image file (Tắt) để không lưu ảnh ra ổ cứng — toàn bộ rác sẽ tự bay sạch mỗi lần tắt máy.

Bấm Next → Finish.

Kiểm tra: Mở This PC, thấy xuất hiện ổ đĩa mới R: dung lượng 4 GB và bên trong đã có sẵn 2 thư mục TEMP và BrowserCache.

Bước 2: Chuyển Windows TEMP / TMP sang ổ Ramdisk
Bạn có thể dùng luôn công cụ tích hợp sẵn của Primo Ramdisk (nhanh hơn chỉnh tay trong Windows):

Trên thanh công cụ của Primo Ramdisk, bấm vào biểu tượng Utilities (hình cờ lê / bảng vẽ) → chọn Change Windows TEMP/TMP Environment Variables.

Ở ô New Value, nhập R:\TEMP (khớp với ký tự ổ bạn vừa tạo).

Tích chọn áp dụng cho cả User Variables và System Variables → bấm Change → Yes → OK.

Kiểm tra: Nhấn Win + R, gõ %temp% và nhấn Enter. Nếu cửa sổ Explorer mở thẳng vào R:\TEMP là đã chuyển thành công.

Bước 3: Chuyển Cache trình duyệt sang ổ Ramdisk
Tùy trình duyệt bạn đang dùng:

Google Chrome / Microsoft Edge / Brave (Nhân Chromium):

Chuột phải vào biểu tượng Shortcut của trình duyệt ngoài Desktop (hoặc thanh Taskbar) → chọn Properties.

Ở ô Target, kéo con trỏ ra cuối dòng, gõ thêm 1 dấu cách rồi dán đoạn sau vào:

Plaintext
--disk-cache-dir="R:\BrowserCache"
(Ví dụ hoàn chỉnh: "C:\Program Files\Google\Chrome\Application\chrome.exe" --disk-cache-dir="R:\BrowserCache").

Bấm Apply → OK, sau đó tắt hẳn trình duyệt và mở lại bằng chính Shortcut đó.

Kiểm tra: Lướt vài trang web rồi mở thư mục R:\BrowserCache, thấy phát sinh các thư mục con Cache\Cache_Data là thành công.

Firefox:

Gõ about:config lên thanh địa chỉ → bấm Accept the Risk and Continue.

Gõ browser.cache.disk.parent_directory vào ô tìm kiếm.

Chọn kiểu String, bấm dấu + và nhập giá trị R:\BrowserCache → khởi động lại Firefox.

(Lưu ý nhỏ: Vì bạn tắt Image File nên nếu cài đặt phần mềm nặng hoặc giải nén file lớn hơn 4 GB vào thư mục %temp%, ổ R: có thể báo đầy — với dàn 120 GB RAM và đã bật DMM, bạn hoàn toàn có thể đặt trần ổ R: lên 8 GB mà không tốn thêm 1 MB RAM nào khi chưa dùng tới).
