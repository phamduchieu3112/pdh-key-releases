# Khắc phục sự cố — PDHKey

## 1. Gõ bị nhân đôi dấu hoặc mất chữ
- **Nguyên nhân phổ biến**: Có một bộ gõ tiếng Việt khác (ví dụ UniKey hoặc bộ gõ Telex/VNI có sẵn của Windows) đang bật cùng lúc với PDHKey.
- **Cách xử lý**: Tắt hoặc thoát bộ gõ kia, hoặc chuyển bố cục bàn phím Windows về **English (United States)** (`Win + Space`).

## 2. Không gõ được tiếng Việt trong cửa sổ chạy quyền Administrator
- Do cơ chế bảo mật **UIPI** của Windows, ứng dụng chạy ở quyền người dùng bình thường như PDHKey không được phép gửi phím vào tiến trình nâng quyền quản trị. Đây là hành vi bảo mật chuẩn của Windows 11.

## 3. Thanh địa chỉ trình duyệt không biến đổi dấu
- Ở v0.1.0, PDHKey chủ động bỏ qua thanh địa chỉ trình duyệt (Omnibox) để tránh xung đột với gợi ý tự hoàn thành gây mất hoặc lặp ký tự. Ô nhập liệu và trình soạn thảo bên trong trang web vẫn gõ bình thường.

## 4. Tổ hợp Ctrl+Shift bị trùng phím đổi ngôn ngữ của Windows
- Nếu bạn bật tùy chọn `Ctrl+Shift` trong PDHKey mà Windows đồng thời đổi layout bàn phím, hãy dùng phím tắt mặc định **`Alt+Z`** hoặc tắt phím tắt chuyển layout trong *Windows Settings → Time & language → Typing → Advanced keyboard settings → Input language hot keys*.

## 5. Phím tắt Alt+Z không phản hồi
- Có thể một ứng dụng khác đang chiếm phím tắt này (ví dụ bảng điều khiển card đồ họa). Hãy mở Cài đặt PDHKey → **Kiểu gõ & Phím tắt** để đổi sang phím tắt khác, hoặc dùng nút chuyển `V/E` trực tiếp ở khay hệ thống.

## 6. Lỗi kiểm tra hoặc tải cập nhật
- Đảm bảo máy có kết nối Internet và không chặn truy cập tới `api.github.com` / `github.com`.
- Nếu GitHub giới hạn tần suất ẩn danh (HTTP 403/429), chờ vài phút rồi thử lại hoặc bấm **Mở trang GitHub Releases** để tải thủ công kèm kiểm tra `SHA256SUMS.txt`.
