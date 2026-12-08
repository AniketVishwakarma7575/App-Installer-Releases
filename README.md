# App-Installer-Releases
Official application installer downloads and release updates for Windows users.
# CodeMentor AI (Desktop Installer)

Official Windows installer releases for **CodeMentor AI** — AI-powered code review with verified fixes, security mappings, and guided learning.

---

## Download (Windows 64-bit)

- **Latest Version:** `v1.0.0`
- **Installer:** [CodeMentor.Setup.1.0.0.exe](https://github.com/AniketVishwakarma7575/App-Installer-Releases/releases/download/v1.0.0/CodeMentor.Setup.1.0.0.exe) (`165 MB`)
- **All Releases:** [Releases Page](https://github.com/AniketVishwakarma7575/App-Installer-Releases/releases)
- **Requirements:** Windows 10 or Windows 11 (64-bit)

---

## Installation

1. Download **`CodeMentor.Setup.1.0.0.exe`** from the link above.
2. Double-click the installer to start the setup wizard.
3. Choose your install folder and shortcut options (Desktop / Start Menu), then click **Install**.
4. Launch **CodeMentor** from the Desktop shortcut or Start Menu.

> **Windows SmartScreen Notice:** The installer is currently unsigned, so Windows may show *"Windows protected your PC"*. Click **More info → Run anyway** to continue.

---

## Updating & Uninstalling

- **Updating:** Close **CodeMentor** completely before running a newer setup `.exe`, and install to the same folder.
- **Uninstalling:** Open **Windows Settings → Apps → Installed apps → CodeMentor → Uninstall**.

---

## Checksum Verification (SHA-256)

```text
d5c28c58fdc3d7a0c60b3a704dc14dc59b7e1efe622b725e0c5b752a7613a098  CodeMentor.Setup.1.0.0.exe
```

Verify in PowerShell:

```powershell
Get-FileHash .\CodeMentor.Setup.1.0.0.exe -Algorithm SHA256
```
