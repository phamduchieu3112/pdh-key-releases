# Chính sách quyền riêng tư & An toàn dữ liệu — PDHKey

## 1. Xử lý ngoại tuyến & Không thu thập văn bản
- Bộ gõ PDHKey hoạt động **100% ngoại tuyến** đối với toàn bộ tính năng nhập liệu tiếng Việt (Telex, Simple Telex, VNI, VIQR), bảng mã cũ, bộ gõ Nhật/Trung/Hàn tích hợp, gõ tắt và quản lý cấu hình.
- Bộ nhớ tạm của bộ gõ chỉ lưu duy nhất âm tiết đang soạn hiện tại và bị xóa ngay khi gặp dấu cách, dấu câu, phím điều hướng, click chuột hoặc chuyển cửa sổ.
- PDHKey **không** ghi tệp nhật ký phím bấm (keylogger), **không** lưu nội dung người dùng đã gõ, **không** sử dụng clipboard để thay thế chữ và **không** gửi bất kỳ nội dung gõ nào qua mạng.

## 2. Bảo vệ ô mật khẩu & Cửa sổ nhạy cảm
- Trên Windows, PDHKey theo dõi sự kiện thay đổi tiêu điểm (`SetWinEventHook`) và truy vấn thuộc tính `IsPassword` của UI Automation / `ES_PASSWORD` trên luồng riêng (không đọc nội dung văn bản trong ô nhập).
- Trên macOS, PDHKey kiểm tra `IsSecureEventInputEnabled()` trong mỗi sự kiện phím để dừng biến đổi ngay khi nhập mật khẩu.
- Khi tiêu điểm thay đổi, kết quả phân loại cũ bị vô hiệu hóa ngay lập tức và bàn phím được chuyển thẳng (`pass-through`) cho tới khi xác nhận an toàn.
- PDHKey bỏ qua ô mật khẩu, màn hình đăng nhập/UAC, cửa sổ nâng quyền quản trị (UIPI) và thanh địa chỉ trình duyệt có gợi ý tự hoàn thành.

## 3. Kết nối mạng duy nhất: Kiểm tra & Tải cập nhật (chỉ ở bản độc lập)
- **Phiên bản Microsoft Store (`9PLQHVJ5L7L6`)**: Không thực hiện bất kỳ kết nối mạng nào tới GitHub (tính năng kiểm tra/tải bộ cài rời bị tắt và mọi cập nhật do Microsoft Store đảm nhận).
- **Phiên bản bộ cài độc lập (GitHub Releases)**: Lưu lượng mạng duy nhất của PDHKey là khi người dùng chủ động kiểm tra/tải cập nhật từ `https://api.github.com/repos/phamduchieu3112/pdh-key-releases/releases/latest` (hoặc mở trang Releases công khai).
- Kết nối sử dụng HTTPS ẩn danh, không cần đăng nhập GitHub hay token cá nhân.
- Tệp cài đặt được đối chiếu chữ ký băm **SHA-256** với `SHA256SUMS.txt` và kiểm tra phần đầu tệp thực thi (`MZ` cho `.exe`, gzip cho `.tar.gz`) trước khi chạy; mọi sai lệch đều hủy cài đặt và xóa tệp tạm.

## 4. Trạng thái chữ ký số
- **Phiên bản Microsoft Store (`9PLQHVJ5L7L6`, `v0.3.1`)**: Gói MSIX phân phối qua Microsoft Store được **Microsoft ký số chính thức** trước khi phát hành tới người dùng.
- **Phiên bản độc lập trên GitHub Releases (`v0.3.1`)**: Bộ cài `.exe` phát hành công khai chưa được ký số Authenticode thương mại (do chưa có chứng thư OV/EV), mặc dù quy trình ký `signtool.exe` đã sẵn sàng cho bản build có chứng thư. Kiểm tra SHA-256 giúp xác minh tính toàn vẹn tệp so với bản phát hành công khai, nhưng **không thay thế** xác thực danh tính nhà phát hành của chứng thư số.
