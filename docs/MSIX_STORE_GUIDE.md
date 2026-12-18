# Hướng dẫn đóng gói & nộp MSIX lên Microsoft Store (PDHKey)

Tài liệu này mô tả quy trình tạo gói **MSIX** cho **PDHKey** và nộp lên **Microsoft Partner Center** bằng tài khoản cá nhân (Microsoft tự ký số gói MSIX khi duyệt).

> [!NOTE]
> **Trạng thái phát hành**: Submission 1 (`v0.3.0.0`) đã được duyệt và phát hành chính thức trên Microsoft Store (`9PLQHVJ5L7L6`) vào ngày `2026-12-18` tại `https://apps.microsoft.com/detail/9PLQHVJ5L7L6`.

---

## 1. Thông tin định danh chính thức (Microsoft Partner Center)

| Trường | Giá trị chính thức |
|---|---|
| `Package/Identity/Name` | `PhmcHiu.PDHKey` |
| `Package/Identity/Publisher` | `CN=85534C47-1FD7-43BB-B77C-A3AD698C2EE2` |
| `Package/Properties/PublisherDisplayName` | `Phạm Đức Hiếu` |
| `DisplayName` | `PDHKey` |
| `Package Family Name (PFN)` | `PhmcHiu.PDHKey_v1q4dh4s3rmbe` |
| `Store ID` | `9PLQHVJ5L7L6` |
| `Store Web URL` | `https://apps.microsoft.com/detail/9PLQHVJ5L7L6` |
| `Store Protocol Link` | `ms-windows-store://pdp/?productid=9PLQHVJ5L7L6` |
| `MSIX Version` | `X.Y.Z.0` (ví dụ `0.3.0.0`, chữ số thứ 4 bắt buộc là `0`) |

---

## 2. Tạo gói MSIX nộp Microsoft Store

Chạy lần lượt trên Windows (PowerShell):

```powershell
.\scripts\generate-msix-assets.ps1
.\scripts\package-msix.ps1 -Mode Store
```

Kết quả đầu ra:
- Gói **chưa ký** (đúng chuẩn Partner Center để Microsoft ký lại): `dist\PDHKey-v<version>-x64.msix`.
- Gói đã loại bỏ hoàn toàn `pdhkey_tsf.dll`, không dùng quyền Admin/UAC, sử dụng `Windows.ApplicationModel.StartupTask` (`PDHKeyStartupTask`), và khai báo phụ thuộc `Microsoft.VCLibs.140.00.UWPDesktop` (`MinVersion="14.0.30704.0"`).

> **Lưu ý thứ tự build cục bộ**: Nếu vừa muốn đóng gói bản Inno Setup (`package-local.ps1`) vừa muốn đóng gói MSIX (`package-msix.ps1`), hãy chạy `package-local.ps1` **trước** (dùng binary chuẩn không có feature `msix-store`), sau đó mới chạy `package-msix.ps1 -Mode Store` (dùng `--features msix-store`).

---

## 3. Kiểm tra cục bộ bằng chứng chỉ tự ký & WACK (PowerShell quyền Administrator)

Để sideload thử nghiệm và chạy **Windows App Certification Kit (`appcert.exe`)** trên máy phát triển, mở **PowerShell (Run as Administrator)**:

```powershell
# 1. Tạo gói MSIX tự ký phục vụ test cục bộ (không ghi đè gói Store trong dist\)
.\scripts\package-msix.ps1 -SelfSignForLocalTest

# 2. Cài đặt tạm chứng chỉ tự ký vào TrustedPeople của máy
$cer = (Resolve-Path .\.local\msix-review\PDHKey-LocalTest.cer).Path
Import-Certificate -FilePath $cer -CertStoreLocation Cert:\LocalMachine\TrustedPeople

# 3. Cài gói MSIX thử nghiệm và kiểm tra chạy thử
Add-AppxPackage -Path .\.local\msix-review\PDHKey-v0.3.0-x64-localtest.msix

# 4. Chạy Windows App Certification Kit (WACK)
& "C:\Program Files (x86)\Windows Kits\10\App Certification Kit\appcert.exe" reset
& "C:\Program Files (x86)\Windows Kits\10\App Certification Kit\appcert.exe" test `
  -apptype desktopconverter `
  -packagefullname (Get-AppxPackage PhmcHiu.PDHKey).PackageFullName `
  -reportoutputpath .\.local\msix-review\wack-report.xml

# 5. Dọn dẹp sau khi kiểm tra xong
Get-AppxPackage PhmcHiu.PDHKey | Remove-AppxPackage
Get-ChildItem Cert:\LocalMachine\TrustedPeople | Where-Object { $_.Subject -eq 'CN=85534C47-1FD7-43BB-B77C-A3AD698C2EE2' } | Remove-Item
```

---

## 4. Checklist điền Microsoft Partner Center (`PDHKey` · `9PLQHVJ5L7L6`)

1. **Packages**:
   - Tải lên tệp `dist\PDHKey-v<version>-x64.msix` (kiểm tra `Get-AuthenticodeSignature` là `NotSigned`).
2. **Properties**:
   - **Category**: `Utilities & tools`
   - **Privacy Policy URL**: `https://github.com/phamduchieu3112/pdh-key-releases/blob/main/docs/PRIVACY_AND_SECURITY.md`
3. **Pricing and availability**:
   - **Pricing**: `Free`
4. **Age ratings (IARC)**:
   - Hoàn thành bảng câu hỏi (ứng dụng tiện ích bộ gõ, không nội dung nhạy cảm/bạo lực/giao dịch).
5. **Store listings**:
   - **Icon**: `assets\app_icon_512.png` (512×512 PNG)
   - **Screenshots**: dùng bộ ảnh từ `docs\screenshots\` (`app-overview-light.png`, `app-typing-dark.png`, `app-ime-light.png`, `app-update-light.png` hoặc chụp bản Store mới nhất).
6. **Submission options → Notes for certification**:
   - Dán nguyên văn mẫu tiếng Anh ở mục 5 bên dưới.

---

## 5. Mẫu tiếng Anh cho mục *Notes for certification* (sẵn copy)

```text
Application overview and justification for restricted capability `runFullTrust`:
PDHKey is a lightweight, 100% offline Vietnamese and multilingual (Vietnamese/English/Japanese/Chinese/Korean) input method editor (IME) for Windows desktop applications.

Why `runFullTrust` is required:
PDHKey runs as a normal standard-user desktop process (no UAC elevation required) and uses the standard Win32 low-level keyboard hook (`WH_KEYBOARD_LL`) together with `SendInput` and UI Automation focus detection (`SetWinEventHook`) so users can type Vietnamese diacritics (Telex, Simple Telex, VNI, VIQR) and built-in CJK compositions seamlessly in any desktop application (Notepad, Office, browsers, IDEs, etc.).

Privacy & security safeguards:
- PDHKey only buffers the current syllable in volatile memory and clears it immediately on space, punctuation, navigation keys, mouse click, or focus change.
- It does NOT log keystrokes, does NOT persist typed content, does NOT touch the clipboard to replace text, and does NOT send any typed text or user data over the network.
- Password fields (`IsPassword` / `ES_PASSWORD`) and browser omniboxes with autocomplete are bypassed safely via pass-through.
- The Microsoft Store build excludes the optional standalone COM DLL (`pdhkey_tsf.dll`), does not request UAC elevation, uses `Windows.ApplicationModel.StartupTask` (`PDHKeyStartupTask`) for optional autostart, and delegates all app updates to the Microsoft Store.

How to test during certification:
1. Launch PDHKey from Start Menu or Microsoft Store ("Open"). The Liquid Glass settings window opens immediately on the "Tổng quan & Gõ thử" (Overview & Typing Test) tab. (When closing the settings window, PDHKey stays accessible via the system tray icon.)
2. Click inside the built-in test box ("Gõ thử") or open Notepad, ensure the mode is Vietnamese (Telex), and type: `tieesng Vieejt` -> it transforms in place into `tiếng Việt`.
3. Press `Alt+Z` (or click the tray icon) to toggle between Vietnamese (`V`) and English (`E`) mode.
4. Open the "Cập nhật" (Updates) tab to confirm Store-compliant update handling without external installer downloads.
```

---

## 6. Quy trình phát hành bản cập nhật mới lên Microsoft Store

1. Tăng phiên bản `version` trong `Cargo.toml` (dạng `X.Y.Z`) và cập nhật `CHANGELOG.md`.
2. Nếu trước đó đã đóng gói bộ cài `.exe`, vẫn chạy `package-local.ps1` trước, sau đó đóng gói MSIX mới:
   ```powershell
   .\scripts\package-msix.ps1 -Mode Store
   ```
   Tệp đầu ra `dist\PDHKey-v<X.Y.Z>-x64.msix` tự động lấy phiên bản `X.Y.Z.0` trong `AppxManifest.xml`.
3. Mở **Microsoft Partner Center → Apps and games → PDHKey → Start update**.
4. Tải lên `dist\PDHKey-v<X.Y.Z>-x64.msix` ở mục **Packages**, cập nhật *What's new in this version* nếu có, giữ nguyên *Notes for certification* ở mục 5 và gửi xét duyệt.
