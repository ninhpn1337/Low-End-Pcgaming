# 🚀 Hướng Dẫn Sử Dụng PrimoCache Chi Tiết (Từ A-Z)

**PrimoCache** là phần mềm tạo bộ nhớ đệm (caching) cấp độ block cho Windows. Nó cho phép bạn sử dụng **RAM vật lý (L1 Cache)** và **ổ cứng SSD tốc độ cao (L2 Cache)** để tăng tốc độ đọc/ghi cho các ổ cứng chậm hơn (HDD hoặc SSD SATA), đồng thời giảm lượng dữ liệu ghi trực tiếp giúp tăng tuổi thọ SSD.

---

## 1. Các khái niệm cốt lõi cần nắm

| Thuật ngữ | Ý nghĩa | Ghi chú thực tế |
| :--- | :--- | :--- |
| **L1 Cache** | Bộ nhớ đệm dùng **RAM** | Tốc độ cực nhanh (hàng chục GB/s), mất dữ liệu khi tắt máy (trừ khi bật Prefetch). |
| **L2 Cache** | Bộ nhớ đệm dùng **SSD** | Tốc độ nhanh, dung lượng lớn, **giữ nguyên dữ liệu cache sau khi tắt máy**. |
| **Block Size** | Kích thước khối dữ liệu đệm | Nên chọn bằng hoặc nhỏ hơn Cluster Size của ổ đĩa (thường là `4 KB` hoặc `16 KB`). |
| **Cache Strategy** | Chiến lược bộ đệm | Chọn `Read & Write` (cả đọc và ghi), `Read-Only` (chỉ đọc), hoặc `Write-Only`. |
| **Defer-Write** | Trì hoãn ghi dữ liệu | Ghi vào RAM trước rồi xả xuống ổ cứng sau. Tăng tốc ghi cực mạnh nhưng **có rủi ro mất dữ liệu nếu mất điện đột ngột**. |
| **Prefetch** | Nạp trước dữ liệu | Tự động nạp lại dữ liệu L1 Cache vào RAM ngay khi khởi động Windows. |
| **Cache Hit Rate** | Tỷ lệ trúng đệm (%) | Tỷ lệ càng cao (lý tưởng > 50-80%) nghĩa là cache hoạt động càng hiệu quả. |

---

## 2. Hướng dẫn thiết lập từng bước

### Bước 1: Tạo phân vùng L2 Cache (Bỏ qua nếu chỉ dùng RAM làm L1)
1. Mở **PrimoCache**, bấm vào biểu tượng **Manage Level-2 Storage** (hình ổ cứng có dấu cộng nhỏ trên thanh công cụ).
2. Chọn một phân vùng trống (hoặc ổ SSD phụ) chưa có dữ liệu.
3. Bấm **Format** để chuyển phân vùng đó sang định dạng chuyên dụng của PrimoCache.

### Bước 2: Tạo Cache Task mới
1. Bấm vào nút **Create a new cache task** (biểu tượng dấu `+` màu xanh ở góc trên bên trái).
2. Tích chọn ổ đĩa hoặc phân vùng bạn muốn tăng tốc (ví dụ: ổ `D:` chứa game, hoặc ổ `C:` chứa Windows).
3. Bấm **Next**.

### Bước 3: Cấu hình thông số Cache
Tại màn hình cấu hình chính, bạn thiết lập các mục sau:

* **Cache Strategy:** Chọn `Read-data & Write-data` (hoặc `Read-data Only` nếu ưu tiên an toàn tuyệt đối).
* **OS Managed Memory (L1 Cache):** Kéo thanh trượt hoặc nhập dung lượng RAM muốn trích ra (ví dụ: có 32GB RAM thì trích 4GB - 8GB; có 64GB-128GB RAM thì trích 16GB - 32GB).
* **Level-2 Cache:** Chọn phân vùng L2 đã tạo ở Bước 1 (nếu có). Bấm vào nút cài đặt cạnh L2 để chỉnh tỷ lệ đọc/ghi (khuyên để `100% Read` để bền SSD L2).
* **Block Size:**
  * Để mặc định `4 KB` cho ổ hệ điều hành (`C:`).
  * Có thể chọn `16 KB` hoặc `32 KB` cho ổ chứa game/phim dung lượng lớn để tiết kiệm RAM quản lý (Memory Overhead).
* **Enable Defer-Write (Tùy chọn):**
  * Tích chọn nếu muốn tăng tốc ghi và giảm hao mòn SSD.
  * Thời gian **Latency**: Khuyên đặt `10s` - `30s` (nếu không có UPS) hoặc `60s` - `300s` (nếu có UPS/Laptop).
  * Chế độ (Mode): Chọn `Native` hoặc `Intelligent` để tối ưu hiệu năng.
* **Prefetch Last Cache:** Tích chọn `Start at Windows Boot` để sau khi khởi động lại máy, dữ liệu game/app hay dùng sẽ tự động được nạp lại vào RAM.

Bấm **Start** để hoàn tất.

---

## 3. Bảng cấu hình gợi ý theo nhu cầu

| Nhu cầu sử dụng | L1 Cache (RAM) | L2 Cache (SSD) | Block Size | Defer-Write | Prefetch |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Gaming (PC nhiều RAM 32GB–128GB)** | 16 GB – 32 GB | Không cần (hoặc 256GB–1TB nếu chứa game trên HDD) | `16 KB` – `32 KB` | Tắt (hoặc `10s` nếu có UPS) | **Bật** |
| **Tăng tốc HDD lưu trữ/làm việc** | 4 GB – 8 GB | 128 GB – 512 GB (`100% Read`) | `16 KB` | **Bật** (`10s` – `30s`) | **Bật** |
| **Bảo vệ SSD cài Windows (`C:`)** | 2 GB – 4 GB | Không dùng | `4 KB` | **Bật** (`10s` – `60s`) | Tùy chọn |
| **Máy tính không có UPS (Ưu tiên an toàn)** | 4 GB – 16 GB | Tùy chọn (`Read-Only`) | `4 KB` – `16 KB` | **Tắt** | **Bật** |

---

## 4. Lưu ý quan trọng để tránh lỗi & mất dữ liệu

> **⚠️ Cảnh báo về Defer-Write:**
> Khi bật `Defer-Write`, dữ liệu mới ghi sẽ nằm tạm trên RAM trước khi được xả xuống ổ cứng. Nếu máy bị **mất điện đột ngột** hoặc **màn hình xanh (BSOD)**, dữ liệu chưa kịp xả sẽ bị mất, thậm chí có thể gây lỗi phân vùng ổ cứng. **Chỉ nên đặt Latency cao khi dùng Laptop hoặc PC có bộ lưu điện (UPS).**

* **Không dùng SSD chậm cache cho SSD nhanh:** Tuyệt đối không lấy SSD SATA làm L2 Cache cho SSD NVMe.
* **Chừa đủ RAM cho hệ thống:** Luôn để trống ít nhất 12GB - 16GB RAM cho Windows và game/phần mềm chạy nền, tránh tình trạng tràn RAM gây giật lag.
* **Theo dõi hiệu năng:** Mở giao diện chính của PrimoCache, xem mục **Cache Hit Rate**. Nếu tỷ lệ này thấp (< 20%) sau nhiều ngày sử dụng, nghĩa là dữ liệu bạn dùng quá phân tán hoặc dung lượng cache đang bị thiếu.
