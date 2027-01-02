# Changelog

## [0.3.4] - 2027-01-02

- Kèm giấy phép sử dụng (`LICENSE`) trong bộ cài Windows, gói Microsoft Store, Linux và macOS. Không thay đổi tính năng.

## [0.3.3] - 2027-01-01

- Bản phát hành để kiểm tra quy trình cập nhật trong ứng dụng, không thay đổi tính năng.

## [0.3.1] - 2026-12-19

### Changed
- **Thiết kế lại trang Giới thiệu PDHKey theo chuẩn doanh nghiệp**: Loại bỏ hoàn toàn mục *Giới hạn đã biết*, bổ sung khung logo Liquid Glass, nút **Sao chép thông tin** hệ thống vào clipboard, lưới 3 trụ cột **Kiến trúc bảo mật & Quyền riêng tư** và bố cục 2 cột **Thông số bản dựng** & **Năng lực sản phẩm**.
- **Tinh gọn tab Ứng dụng (Ứng dụng loại trừ)**: Gỡ bỏ tính năng và giao diện ghi nhớ chế độ V/E theo từng ứng dụng (`per_app_mode` / `app_modes`) để luồng gõ nhất quán theo ngôn ngữ đang chọn, đồng thời vẫn giữ nguyên danh sách ứng dụng loại trừ, tự chuyển tiếng Anh trong Terminal và tương thích ngược khi đọc tệp cấu hình cũ.

## [0.3.0] - 2026-12-17

### Added
- **Phát hành chính thức trên Microsoft Store (MSIX — `9PLQHVJ5L7L6`, xuất bản 2026-12-18)**: Gói MSIX được Microsoft ký số chính thức, tự động cập nhật qua Microsoft Store, dùng `Windows.ApplicationModel.StartupTask` (`PDHKeyStartupTask`) để tự khởi động theo chuẩn Windows và chạy hoàn toàn ở quyền người dùng bình thường (không yêu cầu UAC/Admin hay `pdhkey_tsf.dll`).

### Changed
- **Thiết kế lại toàn bộ 7 tab giao diện cài đặt theo ngôn ngữ Liquid Glass**: Tách rõ lớp điều hướng/bộ chọn kính bán trong suốt (viền sáng 1 px vật lý và điểm nhấn phản sáng dấu mũ logo PDHKey) với lớp nội dung tĩnh tương phản cao chuẩn WCAG AA cho cả giao diện Sáng, Tối và Hệ thống.
- **Tổng quan & Gõ thử**: Đưa tên ngôn ngữ đang bật cạnh bộ chọn kính 5 chế độ (`V / E / 日 / 中 / 한`), giữ nút chuyển nhanh `V / E`, hiển thị kiểu gõ, bảng mã và phím tắt dạng phím bấm trực quan; mở rộng ô gõ thử trực tiếp kèm nút Xóa / Chèn mẫu, làm rõ cảnh báo xung đột bộ gõ và thu gọn hướng dẫn phụ.
- **Kiểu gõ, Ứng dụng, Gõ tắt, Bộ gõ khác, Cập nhật & Giới thiệu**: Bổ sung bộ chọn loại trừ cho kiểu gõ/bảng mã/dấu thanh, công tắc mượt mà có giải thích khi vô hiệu hóa (`W → Ư`), bố cục cột rõ ràng cho ứng dụng/gõ tắt dài và trạng thái trống có hướng dẫn, tách biệt trạng thái TSF với hành động cần quyền Admin (UAC), và luồng cập nhật một hành động chính theo từng trạng thái.
- **Chuyển động có mục đích & Hiệu năng**: Hoạt ảnh trượt liên tục ở bộ chọn ngôn ngữ, thanh điều hướng, công tắc và đổi theme (tôn trọng cài đặt giảm chuyển động và giảm trong suốt của hệ điều hành), không có vòng repaint khi đứng yên.

## [0.2.2] - 2026-12-17

- Sửa khởi động cùng Windows cho tài khoản hiện tại. Bộ cài dọn mục đăng ký sai của bản cũ nếu mục đó trỏ đến đúng tệp PDHKey.
- Giảm hiện tượng chữ biến mất tạm thời khi đặt dấu trong ô nhập phù hợp trên Chrome và Edge.
- Giữ dấu VNI khi nhấn cách hoặc Enter và giữ kết quả hoàn tác bằng phím lặp.
- Đồng bộ phiên bản bộ cài Windows, gói Linux, macOS và tiện ích VS Code.

## [0.2.1] - Bản thử Windows

- Giảm cấp phát khi đặt dấu Unicode và tránh sao chép bảng gõ tắt trên mỗi phím.
- Chuyển lưu cấu hình ra khỏi luồng xử lý bàn phím.
- Giữ dấu VNI khi kết thúc từ và giữ cách gõ phím lặp để hoàn tác.

## [0.2.0] - 2026-12-17

### Added
- **Kiểu gõ mở rộng**: Hỗ trợ thêm **Simple Telex** và **VIQR** (đầy đủ dấu mũ/móc/trăng/thanh, thoát phím `\` và hoàn tác phím lặp) bên cạnh Telex và VNI.
- **Bảng mã cũ**: Hỗ trợ xuất **TCVN3 (ABC)** và **VNI-Windows** kèm xử lý Backspace nhiều byte chính xác cho VNI-Windows.
- **Kiểm tra chính tả & Khôi phục tiếng Anh / mã nguồn**: Tự động phát hiện và hoàn nguyên từ tiếng Anh/từ khóa lập trình (`software`, `windows`, `rust`, `struct`, `getElementById`…) trong câu Việt–Anh mà không ảnh hưởng từ tiếng Việt hợp lệ.
- **Bộ gõ Nhật / Trung / Hàn tích hợp ngoại tuyến**: Nhật (Romaji → Hiragana/Katakana + từ điển Kanji), Trung (Pinyin → Hán tự giản thể) và Hàn (2-beolsik Hangul Jamo ghép/tách tự động).
- **Windows TSF TIP COM DLL (`crates/pdhkey-tsf`)**: Thư viện COM `pdhkey_tsf.dll` triển khai `ITfTextInputProcessorEx`, `ITfKeyEventSink`, `ITfCompositionSink` với cơ chế tự tránh xung đột cùng hook `WH_KEYBOARD_LL`.
- **Tích hợp IDE & Tiện ích VS Code (`integrations/vscode-pdhkey`)**: Tự chuyển `V` trong comment/chuỗi/Markdown và `E` trong mã nguồn; tùy chọn tự chuyển `E` trong Terminal/PowerShell.
- **Hỗ trợ đa nền tảng**: Hỗ trợ Linux IBus (`--engine-stdio` + `ibus-engine-pdhkey` + gói `.tar.gz`), macOS `CGEventTap` (`PDHKey.app` + gói `.tar.gz`), và bộ cài cập nhật đa hệ điều hành trong `updater.rs`.
- **Quy trình ký số & Kiểm thử mở rộng**: Tích hợp `scripts/sign-artifact.ps1` (`signtool.exe` SHA-256 + RFC3161), hỗ trợ `--scale=<f32>` kiểm thử đa DPI (`100%`–`175%`) và bộ kiểm thử tương tác thật trên Chrome, Edge, Windows 11 Notepad, VS Code và Microsoft Word.

## [0.1.0] - 2026-12-17

### Added
- Lõi xử lý tiếng Việt hoàn chỉnh cho Telex và VNI (Unicode dựng sẵn, quy tắc `qu`/`gi`, `ươ`/`uyê`, hai kiểu đặt dấu `hòa`/`hoà`, hoàn tác bằng phím lặp, tùy chọn `w → ư`, tôn trọng ranh giới từ và Backspace).
- Tiến trình nền Win32 gọn nhẹ với biểu tượng khay hệ thống `V`/`E`, hook bàn phím & chuột độ trễ thấp (`WH_KEYBOARD_LL`, `WH_MOUSE_LL`) và theo dõi tiêu điểm không đồng bộ qua UI Automation (`SetWinEventHook`).
- Giao diện cài đặt egui mở theo yêu cầu (giải phóng tài nguyên đồ họa khi đóng) với hỗ trợ giao diện Sáng / Tối / Theo hệ thống và phông chữ Việt + Nhật/Trung/Hàn.
- Phím tắt `Alt+Z`, tùy chọn `Ctrl+Shift` tự hủy khi bấm phím khác hoặc click chuột, ghi nhớ V/E theo ứng dụng, danh sách loại trừ và bảng gõ tắt theo từ.
- Tích hợp liệt kê và chuyển bộ gõ Windows (Nhật, Trung, Hàn…) và tạm dừng khi IME khác đang hoạt động.
- Hệ thống cập nhật ẩn danh qua HTTPS từ GitHub Releases (`phamduchieu3112/pdh-key-releases`) với kiểm tra SemVer và xác minh bắt buộc SHA-256.
- Bộ cài Inno Setup 6 cài theo người dùng (tiếng Việt & tiếng Anh), tự động đóng sạch bản đang chạy và giữ nguyên cấu hình khi nâng cấp.
