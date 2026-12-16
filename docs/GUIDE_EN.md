# PDHKey — English User Guide (v0.2.0)

**PDHKey** is a lightweight, privacy-first Vietnamese and multilingual input method for **Windows 11 x64**, **Linux (IBus)**, and **macOS**, built with Rust and an on-demand egui settings window.

## Key Features
- **Vietnamese Input Methods**: Full **Telex**, **Simple Telex**, **VNI**, and **VIQR** support with uppercase/Caps Lock preservation, `qu`/`gi` and `ươ`/`uyê` rules, Classic (`hòa`) or Modern (`hoà`) tone placement, repeated-key escape (`ee → ê → ee`, `dd → đ → dd`, `as → á → as`, `a11 → a1`), and optional leading `w → ư` (Telex).
- **Output Charsets**: **Precomposed Unicode** (default), **TCVN3 (ABC)**, and **VNI-Windows**.
- **Spellcheck & Auto English/Code Restore**: Automatically restores English and programming keywords (`software`, `windows`, `rust`, `struct`, `getElementById`, etc.) inside mixed Vietnamese–English sentences without altering valid Vietnamese words.
- **Built-in Multilingual Composers (Offline)**:
  - **Japanese**: Romaji → Hiragana/Katakana + offline Kanji candidate conversion (`Space` to cycle, `Enter` to commit, `Escape` to revert).
  - **Chinese**: Pinyin → Simplified Hanzi (`Space` or `1`–`9` selection).
  - **Korean**: Full KS X 5002 2-beolsik Hangul Jamo composition and splitting.
- **IDE Smart Mode & VS Code Extension**: Automatically switches to `V` in comments/strings/Markdown and `E` in code (`integrations/vscode-pdhkey`), plus optional auto-English in terminals.
- **Optional Windows TSF TIP (`pdhkey_tsf.dll`)**: Native Text Services Framework COM DLL alongside the default `WH_KEYBOARD_LL` engine.
- **Anonymous Public Updates**: Checks `https://api.github.com/repos/phamduchieu3112/pdh-key-releases/releases/latest` over HTTPS and enforces SHA-256 verification before launching or staging updates.

## Installation
- **Windows 11 x64**: Download `PDHKey-Setup-v0.2.0-x64.exe` and `SHA256SUMS.txt` from [Releases](https://github.com/phamduchieu3112/pdh-key-releases/releases), verify SHA-256 (`Get-FileHash`), and run the installer. Ensure no other Vietnamese IME (e.g., UniKey) is running simultaneously.
- **Linux x86_64**: Extract `PDHKey-v0.2.0-linux-x86_64.tar.gz` and run `./install-linux.sh` to register the IBus engine.
- **macOS arm64**: Extract `PDHKey-v0.2.0-macos-arm64.tar.gz`, move `PDHKey.app` to `/Applications`, and grant Accessibility permission in System Settings.

## Known Limitations (v0.2.0)
- **Code Signing**: Public release artifacts are not yet Authenticode/Apple-notarized (commercial certificate not supplied), although `scripts/sign-artifact.ps1` is included for certificate-backed builds. Always verify SHA-256 against `SHA256SUMS.txt`.
- **Elevated Windows (UIPI)**: Runs as standard user on Windows; cannot inject keystrokes into elevated (Administrator) windows or UAC prompts.
- **Browser Address Bar**: Safely passes through browser omniboxes/address bars with inline autocomplete to prevent character loss or duplication. Web `<input>`, `<textarea>`, and `contenteditable` fields work normally.
