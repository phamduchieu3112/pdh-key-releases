# Changelog

## [0.1.0] - 2026-12-17

### Added
- Lõi xử lý tiếng Việt hoàn chỉnh cho Telex và VNI (Unicode dựng sẵn, quy tắc `qu`/`gi`, `ươ`/`uyê`, hai kiểu đặt dấu `hòa`/`hoà`, hoàn tác bằng phím lặp, tùy chọn `w → ư`, tôn trọng ranh giới từ và Backspace).
- Tiến trình nền Win32 gọn nhẹ với biểu tượng khay hệ thống `V`/`E`, hook bàn phím & chuột độ trễ thấp (`WH_KEYBOARD_LL`, `WH_MOUSE_LL`) và theo dõi tiêu điểm không đồng bộ qua UI Automation (`SetWinEventHook`).
- Giao diện cài đặt egui mở theo yêu cầu (giải phóng tài nguyên đồ họa khi đóng) với hỗ trợ giao diện Sáng / Tối / Theo hệ thống và phông chữ Việt + Nhật/Trung/Hàn.
- Phím tắt `Alt+Z`, tùy chọn `Ctrl+Shift` tự hủy khi bấm phím khác hoặc click chuột, ghi nhớ V/E theo ứng dụng, danh sách loại trừ và bảng gõ tắt theo từ.
- Tích hợp liệt kê và chuyển bộ gõ Windows (Nhật, Trung, Hàn…) và tạm dừng khi IME khác đang hoạt động.
- Hệ thống cập nhật ẩn danh qua HTTPS từ GitHub Releases (`phamduchieu3112/pdh-key-releases`) với kiểm tra SemVer và xác minh bắt buộc SHA-256.
- Bộ cài Inno Setup 6 cài theo người dùng (tiếng Việt & tiếng Anh), tự động đóng sạch bản đang chạy và giữ nguyên cấu hình khi nâng cấp.
