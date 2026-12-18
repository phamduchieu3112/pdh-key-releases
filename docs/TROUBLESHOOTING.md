# Khắc phục sự cố — PDHKey

## 1. Gõ bị nhân đôi dấu hoặc mất chữ
- **Nguyên nhân phổ biến**: Có một bộ gõ tiếng Việt khác (ví dụ UniKey hoặc bộ gõ Telex/VNI có sẵn của Windows) đang bật cùng lúc với PDHKey, hoặc cả bản **Microsoft Store (MSIX)** và bản **bộ cài `.exe` độc lập** của PDHKey đang chạy song song.
- **Cách xử lý**: Tắt hoặc thoát bộ gõ kia (chỉ giữ một bản PDHKey duy nhất), hoặc chuyển bố cục bàn phím Windows về **English (United States)** (`Win + Space`).

## 2. Không gõ được tiếng Việt trong cửa sổ chạy quyền Administrator
- Do cơ chế bảo mật **UIPI** của Windows, ứng dụng chạy ở quyền người dùng bình thường như PDHKey không được phép gửi phím vào tiến trình nâng quyền quản trị. Đây là hành vi bảo mật chuẩn của Windows 11.

## 3. Thanh địa chỉ trình duyệt không biến đổi dấu
- PDHKey chủ động bỏ qua thanh địa chỉ trình duyệt (Omnibox) để tránh xung đột với gợi ý tự hoàn thành gây mất hoặc lặp ký tự. Các ô `<input>`, `<textarea>` và `contenteditable` bên trong trang web vẫn gõ bình thường.

## 4. Từ tiếng Anh bị biến thành dấu tiếng Việt khi đang bật V
- Đảm bảo đã bật **Kiểm tra chính tả âm tiết tiếng Việt** và **Tự động khôi phục từ tiếng Anh / mã nguồn** trong mục *Kiểu gõ & Phím tắt*, hoặc bật **Simple Telex** nếu muốn tắt phím `W` đầu từ thành `ư`.

## 5. Tổ hợp Ctrl+Shift bị trùng phím đổi ngôn ngữ của Windows
- Nếu bạn bật tùy chọn `Ctrl+Shift` trong PDHKey mà Windows đồng thời đổi layout bàn phím, hãy dùng phím tắt mặc định **`Alt+Z`** hoặc tắt phím tắt chuyển layout trong *Windows Settings → Time & language → Typing → Advanced keyboard settings → Input language hot keys*.

## 6. Phím tắt Alt+Z không phản hồi
- Có thể một ứng dụng khác đang chiếm phím tắt này (ví dụ bảng điều khiển card đồ họa). Hãy mở Cài đặt PDHKey → **Kiểu gõ & Phím tắt** để đổi sang phím tắt khác, hoặc dùng nút chuyển `V/E` trực tiếp ở khay hệ thống.

## 7. TSF TIP trên Windows & quyền Accessibility trên macOS
- Trên Windows, tính năng **TSF TIP (`pdhkey_tsf.dll`)** là tùy chọn bổ sung chỉ có ở bản **bộ cài `.exe` độc lập** và cần quyền Administrator (`regsvr32`) khi đăng ký vào hệ thống; ở chế độ mặc định và trên phiên bản **Microsoft Store**, PDHKey hoạt động bình thường không cần quyền Admin hay UAC.
- Trên macOS, cần cấp quyền trong *System Settings → Privacy & Security → Accessibility* để bộ gõ hoạt động toàn hệ thống.

## 8. Lỗi kiểm tra hoặc tải cập nhật
- Người dùng **Microsoft Store** nhận cập nhật tự động trực tiếp qua Microsoft Store và không sử dụng trình cập nhật GitHub.
- Với bản bộ cài độc lập, đảm bảo máy có kết nối Internet và không chặn truy cập tới `api.github.com` / `github.com`.
- Nếu GitHub giới hạn tần suất ẩn danh (HTTP 403/429), chờ vài phút rồi thử lại hoặc bấm **Mở trang GitHub Releases** để tải thủ công kèm kiểm tra `SHA256SUMS.txt`.

## 9. Notepad mới trên Windows 11 tự đổi chữ sau khi nhấn Space (ví dụ `gõ ` thành `go `)
- Notepad bản mới (`11.x`) có tính năng **Spell check / Autocorrect** tiếng Anh tích hợp sẵn, có thể tự động sửa từ tiếng Việt thành từ tiếng Anh ngay khi bạn nhấn `Space` sau khi PDHKey đã gõ xong.
- **Cách xử lý**: Mở biểu tượng bánh răng (**Settings**) ở góc phải trên của Notepad → tắt **Autocorrect** (hoặc tắt **Spell check** đối với `.txt`).
