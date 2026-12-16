# PDHKey — Bộ gõ tiếng Việt cho Windows 11 x64

**PDHKey** là bộ gõ tiếng Việt nhẹ, an toàn và bảo vệ quyền riêng tư dành cho Windows 11 x64, hỗ trợ **Telex**, **VNI**, **Unicode dựng sẵn**, chuyển nhanh **Việt / Anh (`Alt+Z`)**, ghi nhớ theo ứng dụng, gõ tắt theo từ và tích hợp chuyển bộ gõ Windows (Nhật, Trung, Hàn…).

> Kho lưu trữ này chỉ chứa **tài liệu người dùng, thông tin phát hành, bộ cài đặt và mã kiểm tra toàn vẹn SHA-256** để ứng dụng có thể kiểm tra và tải bản cập nhật ẩn danh qua HTTPS.

## Tải xuống bản mới nhất (v0.1.0)

- **Trang phát hành (Releases)**: https://github.com/phamduchieu3112/pdh-key-releases/releases/latest
- **Tệp cài đặt Windows 11 x64**: `PDHKey-Setup-v0.1.0-x64.exe`
- **Tệp kiểm tra toàn vẹn**: `SHA256SUMS.txt`

### Kiểm tra mã băm SHA-256 trước khi cài
Mở PowerShell tại thư mục chứa tệp vừa tải và chạy:
```powershell
Get-FileHash .\PDHKey-Setup-v0.1.0-x64.exe -Algorithm SHA256
```
Đối chiếu chuỗi băm in ra với tệp `SHA256SUMS.txt` đi kèm trong cùng bản phát hành.

## Hướng dẫn nhanh (Tiếng Việt & English)

### Tiếng Việt
1. Tải và chạy `PDHKey-Setup-v0.1.0-x64.exe` (hỗ trợ giao diện cài đặt tiếng Việt & tiếng Anh, cài theo tài khoản người dùng, không cần quyền quản trị hay cài đặt Rust/Git).
2. Khi PDHKey chạy, biểu tượng **V** / **E** sẽ xuất hiện ở khay hệ thống.
3. Nhấn **`Alt + Z`** hoặc click trái vào biểu tượng khay để chuyển nhanh **Tiếng Việt (V)** / **Tiếng Anh (E)**.
4. Không bật đồng thời hai bộ gõ tiếng Việt (ví dụ UniKey) cùng lúc với PDHKey.
5. Để gỡ cài đặt: **Settings → Apps → Installed apps → PDHKey → Uninstall** (cấu hình cá nhân tại `%LOCALAPPDATA%\PDHKey\config.json` được giữ lại mặc định).

### English Quick Start
1. Download `PDHKey-Setup-v0.1.0-x64.exe` and verify its SHA-256 hash against `SHA256SUMS.txt`.
2. Run the per-user installer (works offline; supports English and Vietnamese UI).
3. Use **`Alt + Z`** or left-click the `V`/`E` tray icon to toggle Vietnamese/English mode.
4. Right-click the tray icon to switch Telex/VNI, access installed Windows East Asian IMEs, open Settings, or check for updates.

## Ảnh chụp màn hình

| Tổng quan & Gõ thử (Sáng) | Kiểu gõ & Phím tắt (Tối) |
| --- | --- |
| ![Tổng quan](docs/screenshots/app-overview-light.png) | ![Kiểu gõ](docs/screenshots/app-typing-dark.png) |

| Bộ gõ Windows | Trình cài đặt PDHKey |
| --- | --- |
| ![Bộ gõ khác](docs/screenshots/app-ime-light.png) | ![Bộ cài đặt](docs/screenshots/installer-select-dir-vi.png) |

## Quyền riêng tư & Giới hạn đã biết (v0.1.0)

- **Quyền riêng tư**: Mọi thao tác xử lý tiếng Việt diễn ra cục bộ trên máy người dùng; không lưu lịch sử phím, không gửi nội dung gõ lên mạng, không dùng clipboard để thay chữ và tự động bỏ qua ô mật khẩu nhận diện qua UI Automation. Xem [docs/PRIVACY.md](docs/PRIVACY.md).
- **Chữ ký số**: Bộ cài v0.1.0 hiện chưa được ký số Authenticode. Windows SmartScreen có thể hiển thị cảnh báo với tệp mới; hãy luôn kiểm tra SHA-256 trước khi chạy và không tắt các lớp bảo vệ của Windows.
- **Cửa sổ Administrator / UAC**: Do PDHKey chạy quyền người dùng bình thường, Windows UIPI chặn gửi phím vào cửa sổ đang chạy Run as Administrator hoặc màn hình UAC.
- **Thanh địa chỉ trình duyệt**: PDHKey bỏ qua an toàn thanh địa chỉ có gợi ý tự hoàn thành để tránh mất hoặc lặp chữ; các ô nhập và trình soạn thảo trong trang web hoạt động bình thường.

## Tài liệu

- [Quyền riêng tư & Bảo mật](docs/PRIVACY.md)
- [Khắc phục sự cố](docs/TROUBLESHOOTING.md)
- [Lịch sử phiên bản](CHANGELOG.md)
