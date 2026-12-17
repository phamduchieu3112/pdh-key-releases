# PDHKey — Bộ gõ tiếng Việt & đa ngôn ngữ gọn nhẹ cho Windows, Linux và macOS

**PDHKey** là bộ gõ tiếng Việt và đa ngôn ngữ mã nguồn riêng tư viết bằng Rust (Win32 / TSF COM / IBus / CoreGraphics + egui), tập trung vào độ chính xác của âm tiết, tự động khôi phục từ tiếng Anh/mã nguồn, an toàn dữ liệu và cập nhật ẩn danh qua GitHub Releases.

## Tính năng nổi bật (v0.3.0)

- **Giao diện Liquid Glass (v0.3.0)**: Thanh điều hướng trái, bộ chọn nhanh 5 ngôn ngữ (`V / E / 日 / 中 / 한`) và các điều khiển chọn lọc dùng vật liệu kính bán trong suốt với đường cong phản sáng lấy cảm hứng từ dấu mũ logo PDHKey; tách lớp nội dung tĩnh tương phản cao chuẩn WCAG AA ở cả giao diện Sáng và Tối, tự tôn trọng tùy chọn giảm chuyển động và giảm trong suốt của hệ điều hành.
- **4 kiểu gõ tiếng Việt**: Hỗ trợ đầy đủ **Telex**, **Simple Telex** (không chuyển `w` đầu từ), **VNI** và **VIQR** (kèm thoát phím `\` và hoàn tác phím lặp `a'' → a'`, `ee → ê → ee`, `dd → đ → dd`, `as → á → as`, `a11 → a1`).
- **3 bảng mã đầu ra**: **Unicode dựng sẵn** (mặc định), **TCVN3 (ABC)** và **VNI-Windows**.
- **Kiểm tra chính tả & Khôi phục tiếng Anh / mã nguồn**: Tự động phát hiện từ tiếng Anh hoặc định danh lập trình (`software`, `windows`, `rust`, `struct`, `getElementById`…) trong câu Việt–Anh tại ranh giới từ và hoàn nguyên chính xác mà không làm hỏng từ tiếng Việt hợp lệ.
- **Quy tắc âm tiết chuẩn**: Bảo toàn chữ hoa/thường và Caps Lock, quy tắc `qu`/`gi`, `ươ`/`uyê`, hai kiểu đặt dấu thanh (`hòa` mặc định hoặc `hoà`), sửa dấu, xóa theo ranh giới từ và tùy chọn `w → ư` (Telex chuẩn).
- **Bộ gõ đa ngôn ngữ tích hợp (Nhật, Trung, Hàn)**:
  - **Tiếng Nhật**: Romaji → Hiragana/Katakana + từ điển Kanji ngoại tuyến (`Space` chọn ứng viên, `Enter` xác nhận, `Escape` hủy).
  - **Tiếng Trung**: Pinyin → Hán tự giản thể ngoại tuyến (`Space` hoặc phím `1`–`9` chọn từ).
  - **Tiếng Hàn**: Hangul 2-beolsik tự động ghép/tách âm tiết Jamo chuẩn (`gksrmf → 한글`, `ekfrl → 달기`).
  - Vẫn giữ khả năng liệt kê và chuyển trực tiếp các bộ gõ Windows có sẵn, tự động tạm dừng khi IME khác đang hoạt động.
- **Tích hợp IDE & Tiện ích VS Code**: Chế độ thông minh cho IDE/Terminal cùng tiện ích `pdhkey-vscode` tự động chuyển `V` trong comment/chuỗi/Markdown và `E` khi viết mã nguồn.
- **Windows TSF TIP (`pdhkey_tsf.dll`)**: Bổ sung COM DLL Text Services Framework tùy chọn bên cạnh engine hook `WH_KEYBOARD_LL` ổn định mặc định.
- **Đa nền tảng**: Bộ cài Windows 11 x64 (`.exe`), gói Linux IBus (`.tar.gz`), gói macOS `PDHKey.app` dùng `CGEventTap` (`.tar.gz`) và gói tiện ích VS Code (`.zip`).
- **Cập nhật ẩn danh qua HTTPS**: Kiểm tra và tải bản mới từ kho phát hành công khai (`phamduchieu3112/pdh-key-releases`), đối chiếu bắt buộc **SHA-256** trước khi cài, giữ nguyên cấu hình.

## Cài đặt & Gỡ cài đặt (Windows 11 x64)

### Cài đặt
1. Tải `PDHKey-Setup-v0.3.0-x64.exe` và `SHA256SUMS.txt` từ trang [Releases](https://github.com/phamduchieu3112/pdh-key-releases/releases).
2. Kiểm tra tính toàn vẹn SHA-256 trong PowerShell:
   ```powershell
   Get-FileHash .\PDHKey-Setup-v0.3.0-x64.exe -Algorithm SHA256
   ```
   Đối chiếu kết quả với `SHA256SUMS.txt`.
3. Chạy bộ cài (hỗ trợ tiếng Việt & tiếng Anh, cài theo tài khoản người dùng, không cần quyền quản trị hay môi trường lập trình).
4. **Lưu ý tránh xung đột**: Không chạy đồng thời hai bộ gõ tiếng Việt (ví dụ UniKey) cùng lúc với PDHKey.

### Linux & macOS
- **Linux (`PDHKey-v0.3.0-linux-x86_64.tar.gz`)**: Giải nén và chạy `./install-linux.sh` (tích hợp IBus qua `PDHKey --engine-stdio`), sau đó chọn *PDHKey* trong cài đặt bàn phím IBus.
- **macOS (`PDHKey-v0.3.0-macos-arm64.tar.gz`)**: Giải nén `PDHKey.app` vào `/Applications`, cấp quyền *Accessibility (Trợ năng)* trong *System Settings → Privacy & Security → Accessibility*.
- **Tiện ích VS Code (`pdhkey-vscode-v0.3.0.zip`)**: Xem hướng dẫn tại `integrations/vscode-pdhkey/README.md`.

### Gỡ cài đặt (Windows)
- Mở **Settings → Apps → Installed apps → PDHKey → Uninstall** (hoặc chạy trình gỡ cài đặt trong thư mục cài đặt).
- Gỡ cài đặt sẽ dọn chương trình, `pdhkey_tsf.dll`, lối tắt và mục tự khởi động, đồng thời giữ lại cấu hình cá nhân tại `%LOCALAPPDATA%\PDHKey\config.json`.

## Phím tắt mặc định

| Phím tắt | Chức năng |
| --- | --- |
| `Alt + Z` | Chuyển đổi nhanh chế độ Tiếng Việt (`V`) / Tiếng Anh (`E`) |
| Click trái biểu tượng khay | Đổi chế độ `V` / `E` |
| Click phải biểu tượng khay | Mở menu kiểu gõ, bảng mã, ngôn ngữ tích hợp, bộ gõ Windows, Cài đặt, Cập nhật, Thoát |

## Ảnh chụp màn hình thực tế

| Giao diện Sáng (Tổng quan & Gõ thử) | Giao diện Tối (Kiểu gõ & Phím tắt) |
| --- | --- |
| ![Tổng quan](docs/screenshots/app-overview-light.png) | ![Kiểu gõ](docs/screenshots/app-typing-dark.png) |

| Bộ gõ đa ngôn ngữ & TSF TIP | Trình cài đặt PDHKey |
| --- | --- |
| ![Bộ gõ khác](docs/screenshots/app-ime-light.png) | ![Bộ cài đặt](docs/screenshots/installer-select-dir-vi.png) |

## Quyền riêng tư & An toàn dữ liệu

- Mọi xử lý gõ tiếng Việt và Nhật/Trung/Hàn diễn ra **hoàn toàn cục bộ và ngoại tuyến**, chỉ giữ trạng thái của âm tiết đang nhập.
- **Không** lưu lịch sử phím, **không** đọc nội dung văn bản người dùng, **không** gửi dữ liệu gõ lên mạng, **không** sử dụng clipboard để thay chữ.
- Tự động bỏ qua ô mật khẩu (Windows UI Automation `IsPassword` / `ES_PASSWORD`, macOS `IsSecureEventInputEnabled`).
- Xem chi tiết tại [docs/PRIVACY_AND_SECURITY.md](docs/PRIVACY_AND_SECURITY.md).

## Giới hạn đã biết (v0.3.0)

- **Chữ ký số**: Bộ cài công khai hiện **chưa được ký số Authenticode** do chưa có chứng thư ký mã thương mại (OV/EV), dù quy trình ký `signtool.exe` đã được tích hợp sẵn. Windows SmartScreen có thể hiển thị cảnh báo; hãy đối chiếu SHA-256 trước khi chạy và không tắt bảo vệ hệ thống.
- **Ứng dụng chạy quyền quản trị (Administrator / UAC)**: PDHKey chạy ở quyền người dùng bình thường và không tự nâng quyền, nên Windows UIPI chặn gửi phím vào cửa sổ đang chạy Run as Administrator hoặc màn hình UAC.
- **Thanh địa chỉ trình duyệt (Omnibox)**: Để tránh mất hoặc lặp ký tự khi trình duyệt gợi ý tự hoàn thành, PDHKey bỏ qua an toàn thanh địa chỉ của trình duyệt; các ô `<input>`, `<textarea>` và `contenteditable` trên trang web hoạt động bình thường.

## Tài liệu bổ sung

- [Hướng dẫn tiếng Anh (English Guide)](docs/GUIDE_EN.md)
- [Quyền riêng tư & Bảo mật](docs/PRIVACY_AND_SECURITY.md)
- [Khắc phục sự cố](docs/TROUBLESHOOTING.md)
- [Hướng dẫn biên dịch từ mã nguồn](docs/BUILDING.md)
- [Lịch sử phiên bản (CHANGELOG)](CHANGELOG.md)
