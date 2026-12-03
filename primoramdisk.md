# ⚡ Hướng Dẫn Sử Dụng PrimoRamdisk Chi Tiết (Từ A-Z)

**PrimoRamdisk** là phần mềm biến một phần bộ nhớ **RAM** thành ổ cứng ảo siêu tốc (RAM Disk). Vì tốc độ của RAM nhanh hơn SSD NVMe gấp nhiều lần và không có giới hạn số lần ghi (TBW), ổ RAM Disk cực kỳ lý tưởng để chứa file tạm (Temp), cache trình duyệt, render video ngắn, hoặc load game dung lượng nhẹ.

---

## 1. Các tính năng & khái niệm quan trọng

| Tính năng / Tùy chọn | Mô tả | Nên dùng khi nào? |
| :--- | :--- | :--- |
| **SCSI Disk** | Giả lập ổ cứng vật lý chuẩn SCSI | Tương thích tốt nhất với mọi phần mềm, hỗ trợ phân vùng, tạo Pagefile. **(Khuyên dùng)** |
| **Direct-IO Disk** | Ổ đĩa truy xuất trực tiếp tốc độ cao | Nhanh hơn SCSI một chút nhưng một số phần mềm (hoặc Windows) có thể không nhận diện như ổ cứng thật. |
| **Dynamic Memory Management (DMM)** | Cấp phát RAM động | **Rất nên bật.** Chỉ chiếm RAM thật khi bạn chép file vào ổ ảo; xóa file sẽ tự động trả RAM lại cho Windows. |
| **Image File** | Lưu nội dung RAM Disk ra ổ cứng thật | Dùng khi bạn muốn **giữ lại dữ liệu** trên RAM Disk sau khi tắt máy và tự động nạp lại khi bật máy. |
| **Compact Mode** | Chế độ nén file ảnh (Image) | Giảm dung lượng file ảnh lưu trên ổ cứng thật, tiết kiệm không gian SSD/HDD. |

---

## 2. Hướng dẫn tạo RAM Disk từng bước

### Bước 1: Khởi tạo ổ đĩa mới
1. Mở **PrimoRamdisk**, bấm vào biểu tượng **Create a new disk** (dấu `+` màu xanh ở góc trên bên trái).
2. Chọn **Create a new disk with default settings** hoặc **Customize settings** (chọn Customize để tùy chỉnh đầy đủ) -> Bấm **Next**.

### Bước 2: Chọn dung lượng và loại ổ đĩa
* **Disk Size:** Nhập dung lượng ổ RAM bạn muốn tạo (ví dụ: `4096 MB` = 4GB, hoặc `16384 MB` = 16GB).
* **Disk Type:** Chọn **SCSI Disk** để đảm bảo độ tương thích cao nhất.
* **Drive Letter:** Chọn ký tự ổ đĩa (ví dụ: `R:` cho dễ nhớ là RAM Disk).
* Bấm **Next**.

### Bước 3: Cấu hình bộ nhớ (Memory Settings)
* Tích chọn **Dynamic Memory Management (DMM)** để tránh lãng phí RAM khi ổ ảo đang trống.
* Tích thêm **Compact Mode** (tùy chọn) nếu dùng kèm Image File.
* Bấm **Next**.

### Bước 4: Định dạng hệ thống tệp (File System Settings)
* **File System:** Chọn **NTFS** (hỗ trợ file > 4GB, nén file, phân quyền tốt).
* **Cluster Size:** Chọn `4 KB` (mặc định) hoặc `16 KB` / `64 KB` nếu chủ yếu chứa file dung lượng lớn.
* **Volume Label:** Đặt tên ổ đĩa (ví dụ: `RAMDisk`).
* **Create 'TEMP' folder:** Tích chọn ô này nếu bạn định chuyển thư mục tạm của Windows/trình duyệt sang đây.
* Bấm **Next**.

### Bước 5: Cấu hình lưu dữ liệu (Image File Settings)
* **Nếu chỉ dùng chứa file tạm (Temp/Cache):** Bỏ tích `Enable Associated Image File`. Dữ liệu sẽ sạch bóng mỗi lần khởi động lại máy (rất sạch và nhanh).
* **Nếu muốn giữ dữ liệu (chứa Game/App):**
  1. Tích chọn **Enable Associated Image File**.
  2. Chọn đường dẫn lưu file `.vdf` trên ổ SSD thật.
  3. Chọn chế độ **Load and Save**:
     * `Save at Shutdown`: Tự lưu dữ liệu xuống SSD khi tắt máy.
     * `Timing Save`: Tự động lưu định kỳ (ví dụ mỗi 15–30 phút) để phòng mất điện.
* Bấm **Next** -> **Finish** để hoàn tất. Ổ đĩa mới sẽ xuất hiện ngay trong **This PC**.

---

## 3. Bảng ứng dụng thực tế & Cấu hình gợi ý

| Mục đích sử dụng | Dung lượng gợi ý | Loại ổ đĩa | DMM (RAM động) | Image File (Lưu dữ liệu) |
| :--- | :--- | :--- | :--- | :--- |
| **Chứa Windows Temp & Cache trình duyệt** | 2 GB – 4 GB | `SCSI` | **Bật** | **Tắt** (Tự dọn rác mỗi lần tắt máy) |
| **Scratch Disk cho Photoshop / Premiere** | 8 GB – 32 GB | `Direct-IO` hoặc `SCSI` | **Bật** | **Tắt** |
| **Chơi game nhẹ / Game load nhiều file nhỏ** | 16 GB – 64 GB | `SCSI` | **Bật** | **Bật** (`Load Only` hoặc `Load & Save`) |
| **Compile code / Chạy Docker / Máy ảo tạm** | 8 GB – 32 GB | `SCSI` | **Bật** | Tùy chọn |

---

## 4. Mẹo tận dụng RAM Disk hiệu quả

### Chuyển thư mục Temp của Windows sang RAM Disk
1. Nhấn `Win + S`, gõ **Edit the system environment variables** -> chọn **Environment Variables**.
2. Ở mục **User variables**, sửa cả 2 biến `TEMP` và `TMP` thành `R:\TEMP` (thay `R:` bằng ký tự ổ RAM Disk của bạn).
3. Khởi động lại máy để áp dụng. Việc này giúp giảm đáng kể lượng dữ liệu ghi rác lên SSD chính.

---

## 5. Lưu ý quan trọng

> **⚠️ Dữ liệu trên RAM sẽ mất khi mất điện:**
> RAM là bộ nhớ khả biến. Nếu bạn không bật tính năng **Image File** (hoặc bị mất điện đột ngột trước khi kịp Save), toàn bộ dữ liệu trên RAM Disk sẽ biến mất hoàn toàn. **Không lưu tài liệu quan trọng chưa sao lưu trên RAM Disk.**

* **Thời gian tắt/mở máy:** Nếu bạn tạo RAM Disk lớn (ví dụ 32GB) và bật `Load and Save` bằng Image File, thời gian khởi động và tắt Windows sẽ chậm đi tương ứng với tốc độ đọc/ghi của ổ SSD chứa file ảnh.
* **Cân đối dung lượng:** Nếu bật **DMM**, bạn có thể đặt dung lượng ổ RAM lớn hơn một chút, nhưng vẫn cần chú ý không chép đầy ổ vượt quá lượng RAM trống thực tế của máy để tránh hệ thống bị treo hoặc tràn sang Pagefile.
