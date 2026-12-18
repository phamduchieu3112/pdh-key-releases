# Hướng dẫn biên dịch & đóng gói từ mã nguồn — PDHKey

## Yêu cầu môi trường

### Windows 11 x64
- Rust toolchain `stable-x86_64-pc-windows-msvc` (`rustc`, `cargo`, `rustfmt`, `clippy`)
- Visual Studio 2022 Build Tools (Desktop development with C++ + Windows 11 SDK)
- Inno Setup 6 (`ISCC.exe`)
- Node.js (để chạy kiểm thử tiện ích VS Code `integrations/vscode-pdhkey/test_context.js`)
- Python 3.12 + Pillow (nếu cần tái sinh biểu tượng trong `assets/` và `packaging/windows/`)

### Linux (Ubuntu / Debian)
- `libx11-dev libxcb-shape0-dev libxcb-xfixes0-dev libxkbcommon-dev libxkbcommon-x11-dev libwayland-dev libgl1-mesa-dev pkg-config python3`

### macOS (Apple Silicon / Intel)
- Xcode Command Line Tools + Rust `stable`

## Kiểm tra & biên dịch
```powershell
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
node integrations/vscode-pdhkey/test_context.js
cargo build --workspace --release --locked --target x86_64-pc-windows-msvc
```

## Đóng gói phát hành

### Windows (.exe + VS Code .zip + SHA256SUMS.txt)
```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\package-local.ps1
```
(Tùy chọn ký số Authenticode nếu có chứng thư: đặt `PDHKEY_SIGN_THUMBPRINT` hoặc `PDHKEY_SIGN_PFX` + `PDHKEY_SIGN_PASSWORD` trước khi chạy `package-local.ps1`.)

Sản phẩm tạo ra nằm tại:
- `dist\PDHKey-Setup-v0.3.1-x64.exe`
- `dist\pdhkey-vscode-v0.3.1.zip`
- `dist\SHA256SUMS.txt`

### Windows Microsoft Store (MSIX)
```powershell
.\scripts\generate-msix-assets.ps1
.\scripts\package-msix.ps1 -Mode Store
```
Sản phẩm tạo ra nằm tại `dist\PDHKey-v0.3.1-x64.msix` (chưa ký để Microsoft ký số khi nộp Partner Center). Xem chi tiết quy trình kiểm thử WACK và nộp bản cập nhật tại [docs/MSIX_STORE_GUIDE.md](MSIX_STORE_GUIDE.md).

### Linux & macOS
```bash
cargo build --release --locked
bash ./scripts/package-linux.sh   # hoặc ./scripts/package-macos.sh
```
