# Changelog

## [0.2.2] - 2026-12-17

- Sửa lỗi PDHKey không tự chạy khi đăng nhập Windows dù đã bật **Khởi động cùng Windows**. Bộ cài dọn mục khởi động cũ nếu mục này trỏ đến đúng tệp PDHKey của bản đang nâng cấp.
- Giảm số ký tự phải xóa khi đặt dấu tiếng Việt trong các ô nhập tương thích trên Chrome và Edge.
- Giữ dấu VNI khi nhấn phím cách hoặc Enter và giữ kết quả hoàn tác khi gõ lặp phím.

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
