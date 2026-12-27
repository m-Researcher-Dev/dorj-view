# Installation Guide — DORJ Desktop 1.1.0

> **Release availability:** DORJ Desktop 1.1.0 is published on the [DORJ 1.1.0 GitHub Release](https://github.com/m-Researcher-Dev/dorj-view/releases/tag/v1.1.0). Download only from that release and verify SHA-256 before running any package. Online mode requires a compatible self-configured HTTPS backend; no public production backend is provided. Do not install packages from unofficial sources.

## 1. Choose your download

The 1.1.0 release provides four packages plus the checksum manifest:

| Your Windows | Recommended file | Alternative |
| --- | --- | --- |
| 64-bit Windows (most PCs) | `DORJ-1.1.0-windows-x64-setup.exe` | `DORJ-1.1.0-windows-x64-portable.zip` |
| 32-bit Windows | `DORJ-1.1.0-windows-x86-setup.exe` | `DORJ-1.1.0-windows-x86-portable.zip` |
| Any | `SHA256SUMS.txt` (required for verification) | — |

- Not sure about your architecture? Open **Settings → System → About** and check **System type**: use **x64** for a 64-bit operating system, or **x86** for a 32-bit operating system. The x86 build can also run on 64-bit Windows under WOW64, but x64 is recommended.
- **Setup** installs per-user, creates Start Menu shortcuts, registers **DORJ Desktop** in Windows Settings → Apps, and includes an uninstaller.
- **Portable** is a ZIP that runs from a folder without installation.
- Only the five files listed in [RELEASE_NOTES.md](../RELEASE_NOTES.md) are part of the published release. The package files are not stored in Git history.

## 2. Verify SHA-256 before running anything

Download `SHA256SUMS.txt` from the release page. Place the packages and `SHA256SUMS.txt` in the same folder, then verify.

**PowerShell** (one file at a time):

```powershell
Get-FileHash .\DORJ-1.1.0-windows-x64-setup.exe -Algorithm SHA256
```

Compare the hex digest with the matching line in `SHA256SUMS.txt`. The comparison is case-insensitive for the hex digits.

**Git Bash / MSYS2 / a shell with `sha256sum`** (verifies all four packages at once):

```bash
sha256sum -c SHA256SUMS.txt
```

Expected output is four `OK` lines. If any digest does not match, or the file came from anywhere other than the official release, do not run it. A verified copy of the manifest is also available at [SHA256SUMS.txt](../SHA256SUMS.txt).

## 3A. Install with the Setup edition (recommended)

1. Double-click the Setup executable, for example `DORJ-1.1.0-windows-x64-setup.exe`.
2. **Windows SmartScreen note:** 1.1.0 binaries are unsigned (`NotSigned`), so Windows may show **"Windows protected your PC"** or an **Unknown Publisher** warning. Verify the SHA-256 first; only then choose **More info → Run anyway** if the checksum matches. This release does not claim SmartScreen warnings are absent.
3. Accept the license terms. The license is a proprietary preview license; third-party license texts are in the package's `licenses/` folder.
4. Keep the default destination `%LOCALAPPDATA%\Programs\DORJ` or choose another folder. Setup installs **per-user** and does **not** require administrator elevation.
5. Finish setup.
6. Launch **DORJ Desktop** from **Start Menu → DORJ → DORJ Desktop** (or Start Menu → DORJ Desktop) and approve the **User Account Control (UAC)** prompt. `DORJ.exe` embeds a `requireAdministrator` manifest because installation operations may need administrative rights.

> Launching `DORJ.exe` from a non-elevated script or terminal can fail with Win32 error `740` ("The requested operation requires elevation"). This is expected; launch through Explorer/Start Menu and approve UAC, or run the terminal as Administrator.

## 3B. Use the Portable edition (no installation)

1. Right-click the downloaded ZIP, choose **Extract All…**, and extract it to a writable folder such as `%LOCALAPPDATA%\DORJ-App`.
2. Keep the extracted layout intact: `DORJ.exe`, `README.txt`, `LICENSE.txt`, `resources\`, `tools\`, and `licenses\` must remain together.
3. Run `DORJ.exe` from the extracted folder and approve the **UAC** prompt.
4. No uninstaller is needed; delete the extracted folder to remove the portable copy.

## 4. First launch and Local/Offline mode

- The interface is Persian and right-to-left by default.
- Because no backend URL is configured in this build, the login area indicates that no server is configured. **You do not need a server or account for Local/Offline mode.**
- Click the **Local/Offline** entry in the navigation rail or press **F7**.
- Choose a folder with the native folder picker. DORJ scans only that folder, lists `.exe`, `.msi`, and `.msp` candidates with metadata/icons, and skips unsupported items with reasons. Tick the applications you want and click **Install Selected**.
- Full details are in [USER-GUIDE.md](USER-GUIDE.md).

## 5. Optional: configure your own backend for Online mode

Online mode is only usable with a compatible DORJ backend over HTTPS that you operate or are authorized to use. **No public production server is provided with this release and no server URL is baked into the client.**

Run from an elevated Command Prompt (or an interactive shell where you can approve UAC):

```bat
cd /d "%LOCALAPPDATA%\Programs\DORJ"
DORJ.exe --set-server https://your-dorj-server.example
```

- `--set-server <url>` saves the URL to `%LOCALAPPDATA%\DORJ\settings.json` and exits. Because `DORJ.exe` requires elevation, launching it from a non-elevated terminal may trigger UAC or fail with error `740` in non-interactive scripts.
- `--server <url>` saves the URL and starts the app.
- Remote URLs must use `https://`. Plain `http://` is accepted only for loopback hosts (`127.0.0.1`, `localhost`, `::1`).
- In 1.1.0 the configured server address is displayed read-only on the login screen.
- The `DORJ_API_BASE_URL` environment variable overrides the saved URL for the current process without persisting it.

## 6. Uninstall

**Setup edition**

1. Open **Windows Settings → Apps → Installed apps** (or Control Panel → Programs and Features).
2. Select **DORJ Desktop → Uninstall**. Alternatively run `Uninstall.exe` inside the installation folder or use the Start Menu uninstall shortcut.
3. Program files, Start Menu shortcuts, the uninstaller, and the uninstall registry entry are removed.
4. Your user data under `%LOCALAPPDATA%\DORJ` (settings, logs, local state, downloaded artifacts) is intentionally preserved. Delete that folder manually if you want a complete cleanup.

**Portable edition**

1. Delete the extracted folder.
2. Optionally delete `%LOCALAPPDATA%\DORJ` and `%ProgramData%\Dorj` to remove user/device data.

## 7. Common problems

See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for UAC error `740`, SmartScreen, Local/Offline scan exclusions, server configuration, and log locations. For security issues, follow [SECURITY.md](../SECURITY.md) instead of posting exploit details publicly.
