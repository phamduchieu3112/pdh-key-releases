# PDHKey — English User Guide (v0.3.0)

**PDHKey** is a lightweight, privacy-first Vietnamese and multilingual input method for **Windows 11 x64**, **Linux (IBus)**, and **macOS**, built with Rust and an on-demand Liquid Glass egui settings window.

<a href="https://apps.microsoft.com/detail/9PLQHVJ5L7L6">
  <img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Download PDHKey from Microsoft Store" />
</a>

## Key Features
- **Liquid Glass Settings UI (v0.3.0)**: Translucent navigation rail and 5-language switcher (`V / E / 日 / 中 / 한`) paired with high-contrast WCAG AA content surfaces in Light, Dark, and System themes, respecting OS reduced-motion and reduced-transparency preferences.
- **Vietnamese Input Methods**: Full **Telex**, **Simple Telex**, **VNI**, and **VIQR** support with uppercase/Caps Lock preservation, `qu`/`gi` and `ươ`/`uyê` rules, Classic (`hòa`) or Modern (`hoà`) tone placement, repeated-key escape (`ee → ê → ee`, `dd → đ → dd`, `as → á → as`, `a11 → a1`), and optional leading `w → ư` (Telex).
- **Output Charsets**: **Precomposed Unicode** (default), **TCVN3 (ABC)**, and **VNI-Windows**.
- **Spellcheck & Auto English/Code Restore**: Automatically restores English and programming keywords (`software`, `windows`, `rust`, `struct`, `getElementById`, etc.) inside mixed Vietnamese–English sentences without altering valid Vietnamese words.
- **Built-in Multilingual Composers (Offline)**:
  - **Japanese**: Romaji → Hiragana/Katakana + offline Kanji candidate conversion (`Space` to cycle, `Enter` to commit, `Escape` to revert).
  - **Chinese**: Pinyin → Simplified Hanzi (`Space` or `1`–`9` selection).
  - **Korean**: Full KS X 5002 2-beolsik Hangul Jamo composition and splitting.
- **IDE Smart Mode & VS Code Extension**: Automatically switches to `V` in comments/strings/Markdown and `E` in code (`integrations/vscode-pdhkey`), plus optional auto-English in terminals.
- **Optional Windows TSF TIP (`pdhkey_tsf.dll`)**: Native Text Services Framework COM DLL included in the standalone installer alongside the default `WH_KEYBOARD_LL` engine (excluded in the Microsoft Store MSIX package so it runs strictly without UAC elevation).
- **Updates**: The **Microsoft Store** edition is signed by Microsoft and updated automatically by Microsoft Store. Standalone builds check `https://api.github.com/repos/phamduchieu3112/pdh-key-releases/releases/latest` over anonymous HTTPS and enforce SHA-256 verification before launching or staging updates.

## Installation
- **Windows 11 x64 — Microsoft Store (Recommended)**: Install directly from [Microsoft Store (`9PLQHVJ5L7L6`)](https://apps.microsoft.com/detail/9PLQHVJ5L7L6) (or `ms-windows-store://pdp/?productid=9PLQHVJ5L7L6`). Officially signed by Microsoft (no SmartScreen prompt), automatically updated via Store, and runs without UAC/Admin or `pdhkey_tsf.dll`.
- **Windows 11 x64 — Standalone Installer**: Download `PDHKey-Setup-v0.3.0-x64.exe` and `SHA256SUMS.txt` from [Releases](https://github.com/phamduchieu3112/pdh-key-releases/releases), verify SHA-256 (`Get-FileHash`), and run the installer. Ensure no other Vietnamese IME (e.g., UniKey) is running simultaneously, and do not run both the Microsoft Store edition and the standalone `.exe` edition at the same time.
- **Linux x86_64**: Extract `PDHKey-v0.3.0-linux-x86_64.tar.gz` and run `./install-linux.sh` to register the IBus engine.
- **macOS arm64**: Extract `PDHKey.app` from `PDHKey-v0.3.0-macos-arm64.tar.gz`, move it to `/Applications`, and grant Accessibility permission in System Settings.

## Known Limitations (v0.3.0)
- **Code Signing**: The **Microsoft Store** package is officially signed by Microsoft. Public standalone release artifacts on GitHub Releases are not yet Authenticode/Apple-notarized (commercial certificate not supplied), although `scripts/sign-artifact.ps1` is included for certificate-backed builds. Always verify SHA-256 against `SHA256SUMS.txt` or use the Microsoft Store edition on Windows.
- **Elevated Windows (UIPI)**: Runs as standard user on Windows; cannot inject keystrokes into elevated (Administrator) windows or UAC prompts.
- **Browser Address Bar**: Safely passes through browser omniboxes/address bars with inline autocomplete to prevent character loss or duplication. Web `<input>`, `<textarea>`, and `contenteditable` fields work normally.
