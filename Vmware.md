# Tối ưu hiệu năng VMware Workstation (Tắt Disk Paging / Swap)

Cấu hình toàn cục (Global Config) giúp ép VMware Workstation lưu toàn bộ bộ nhớ máy ảo trên RAM vật lý thay vì tạo file `.vmem` trên ổ cứng, giúp giảm tối đa độ trễ I/O và tránh tình trạng treo/giật máy ảo.


 C:\ProgramData\VMware\VMware Workstation\config.ini

```
mainMem.useNamedFile = "FALSE"
MemTrimRate = "0"
sched.mem.pshare.enable = "FALSE"
prefvmx.minVmMemPct = "100"
```

| Tham số | Giá trị | Tác dụng |
| :--- | :---: | :--- |
| `mainMem.useNamedFile` | `"FALSE"` | Ngăn VMware tạo file `.vmem` (file ánh xạ RAM) trong thư mục máy ảo, giảm ghi/đọc liên tục lên SSD/HDD. |
| `MemTrimRate` | `"0"` | Tắt cơ chế tự động thu hồi RAM từ máy ảo trả về host, tránh tình trạng máy ảo bị khựng khi cần dùng lại RAM. |
| `sched.mem.pshare.enable` | `"FALSE"` | Tắt tính năng Transparent Page Sharing (quét và gộp các trang RAM trùng lặp giữa các máy ảo), giúp giảm tải CPU. |
| `prefvmx.minVmMemPct` | `"100"` | Ép VMware cấp phát và giữ 100% dung lượng RAM của máy ảo trên RAM vật lý của máy host, không đẩy sang pagefile. |

# Keep VMs running after Workstation closes - đóng UI là vẫn chạy ngầm
Nếu bạn vẫn muốn dùng giao diện Workstation để quản lý và bấm nút Power on, sau đó tắt UI đi cho nhẹ máy:

Mở VMware Workstation → vào Edit → Preferences...

Chọn tab Workspace, tích chọn ô Keep VMs running after Workstation closes → bấm OK.

Sau khi bấm bật tất cả các VM cần dùng, bạn chỉ việc bấm dấu X đóng cửa sổ VMware Workstation lại. Toàn bộ giao diện vmware.exe sẽ tắt hẳn, còn các máy ảo vmware-vmx.exe tự động chuyển sang chạy ngầm (nogui) hoàn toàn.

<img width="654" height="726" alt="vmware_8ElrjUt75Y" src="https://github.com/user-attachments/assets/1d9d2f57-e9a8-4e27-a6a5-457c1bd3f48e" />
