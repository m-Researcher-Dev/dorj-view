# DORJ Desktop 1.1.0 — Release Notes

**Version:** 1.1.0 (native PE version `1.1.0.0`)

**Date:** 2026-12-27

**Status:** Published — [GitHub Release v1.1.0](https://github.com/m-Researcher-Dev/dorj-view/releases/tag/v1.1.0)

> **Publication status:** DORJ Desktop 1.1.0 packages and checksums were published on GitHub Releases on **2026-12-27**. Production Online backend verification remains pending and is disclosed below; see [docs/RELEASE-PROCESS.md](docs/RELEASE-PROCESS.md).
>
> **Online mode notice:** No public production DORJ backend is operated for this release. Online mode requires a compatible DORJ HTTPS backend that you operate yourself or have been given access to. Local/Offline mode works fully without an account, backend, or network connection.

## Features

- Native C++17 / wxWidgets 3.4 Windows desktop client for x64 and x86, with no WebView2, Electron, Python, or .NET runtime.
- Software discovery through two Online request modes:
  - **"Suitable for my computer"** — compatibility-oriented selection.
  - **"Based on my description"** — natural-language request.
- Two installation modes sharing the same native installation engine:
  - **Local/Offline mode** — discover and install software already present in a folder on your PC, with no account, backend, or network connection.
  - **Online mode** — server-driven recommendations, job/session flow, and verified downloads (requires a configured compatible HTTPS backend).
- Local folder-based software discovery using the native folder picker:
  - Scans only the selected folder safely, with bounded depth/counts and no symlink/reparse-point traversal, system directories, drive roots, or network paths.
  - Discovers `.exe` installers plus recognized `.msi`/`.msp` packages and reports skipped items with reasons.
  - Reads PE version metadata and MSI properties without executing packages, and extracts embedded application icons with a local fallback icon.
  - Displays candidate icon, name, filename, version, publisher, type, path, and status.
- Checkbox-based multi-selection with **Install Selected**; checked items are installed sequentially, each with independent progress and result.
- Installation engine with silent-install recipes for MSI, Inno Setup, NSIS, and WiX Burn packages, interactive GUI fallback for manual installer steps, and post-install uninstall-registry verification. Real-install coverage in 1.1.0 includes per-user MSI and NSIS fixtures and the GUI fallback path.
- Built-in safe ZIP extractor and bundled unmodified **7-Zip Extra 26.06** (`7za.exe`) and **RARLAB UnRAR 7.30** (`UnRAR.exe`) tools for 7z and RAR archives.
- SHA-256 integrity verification for downloads and release packages, plus strict artifact validation and path-traversal/symlink/decompression-bomb protections during extraction.
- Honest installation outcome reporting: confirmed success, success with reboot required, confirmed failure, manual verification required, inconclusive, user-interaction, and cancellation are reported distinctly; no automatic success is forced when post-install evidence is absent.
- Built with static C++ runtime, wxWidgets 3.4.0, OpenSSL 3.0.22, and libcurl 8.24.0; only Windows system DLLs are imported.
- Persian-first right-to-left interface with bundled Vazirmatn font; Online requests accept Persian or English text.

## Downloads

All official downloads are available from the [DORJ 1.1.0 GitHub Release](https://github.com/m-Researcher-Dev/dorj-view/releases/tag/v1.1.0). The release contains exactly these five files:

| File | Architecture | Edition | Size (bytes) |
| --- | --- | --- | ---: |
| [DORJ-1.1.0-windows-x64-setup.exe](https://github.com/m-Researcher-Dev/dorj-view/releases/download/v1.1.0/DORJ-1.1.0-windows-x64-setup.exe) | 64-bit (x64) | Setup installer | 7,273,003 |
| [DORJ-1.1.0-windows-x64-portable.zip](https://github.com/m-Researcher-Dev/dorj-view/releases/download/v1.1.0/DORJ-1.1.0-windows-x64-portable.zip) | 64-bit (x64) | Portable ZIP | 9,496,057 |
| [DORJ-1.1.0-windows-x86-setup.exe](https://github.com/m-Researcher-Dev/dorj-view/releases/download/v1.1.0/DORJ-1.1.0-windows-x86-setup.exe) | 32-bit (x86) | Setup installer | 7,398,322 |
| [DORJ-1.1.0-windows-x86-portable.zip](https://github.com/m-Researcher-Dev/dorj-view/releases/download/v1.1.0/DORJ-1.1.0-windows-x86-portable.zip) | 32-bit (x86) | Portable ZIP | 9,540,534 |
| [`SHA256SUMS.txt`](https://github.com/m-Researcher-Dev/dorj-view/releases/download/v1.1.0/SHA256SUMS.txt) | — | SHA-256 checksum manifest | 402 |

- **Setup installer:** Install per-user into `%LOCALAPPDATA%\Programs\DORJ`, create Start Menu shortcuts, register **DORJ Desktop** in Windows Settings → Apps, and include an uninstaller. The installer itself does not require administrator elevation.
- **Portable ZIP:** Extract to a writable folder and run `DORJ.exe`; no installation or uninstaller is required. Keep the extracted folder layout intact.
- **Choose x64** for 64-bit Windows (recommended on most PCs) and **x86** for 32-bit Windows. The x86 build can also run on 64-bit Windows under WOW64.

### SHA-256 checksums (published 1.1.0 assets)

```text
6c7c400d7fa472e05f4f129b6be52d07b719f2bbe6e0d01be871206a4d8a4222  DORJ-1.1.0-windows-x64-portable.zip
055ecdb4da08c94abd4005cd130c2d4cb9d7a62414b6cac53a3e3eb863843a5e  DORJ-1.1.0-windows-x64-setup.exe
7444885ac49238df23a4bda87e17b926260aacf6b46f53dcefb90d88f99f05b6  DORJ-1.1.0-windows-x86-portable.zip
f5eb6f2559c1af365f4929afd81c1b30cdc65afdf940db97b1fe453fa27cda82  DORJ-1.1.0-windows-x86-setup.exe
```

The same digests are stored in [SHA256SUMS.txt](SHA256SUMS.txt).

### Screenshots (DORJ Desktop 1.1.0)

<p align="center">
  <img src="screenshots/login.png" alt="DORJ Desktop 1.1.0 login screen with no backend configured" width="48%">
  <img src="screenshots/local-offline.png" alt="DORJ Desktop 1.1.0 Local/Offline scan showing a discovered DORJ setup package" width="48%">
</p>
<p align="center"><em>DORJ Desktop 1.1.0 Login screen (no backend configured) and Local/Offline folder scan showing a discovered DORJ 1.1.0 setup package.</em></p>

> Captured from a build using the identical 1.1.0 source and resources with the launch manifest set to `asInvoker` for the non-elevated capture session; the published binaries retain `requireAdministrator`. Online account screens require a compatible backend; no public backend is provided.

## Installation Instructions

Always verify SHA-256 hashes before running any downloaded file (see **Security** below).

### Setup installer (x64 or x86)

1. Download `DORJ-1.1.0-windows-<arch>-setup.exe` and `SHA256SUMS.txt`.
2. Verify the SHA-256 hash before running.
3. Run the setup executable. It installs per-user into `%LOCALAPPDATA%\Programs\DORJ`; the installer itself does not require administrator elevation.
4. Launch **DORJ Desktop** from the Start Menu. Because `DORJ.exe` can be asked to run installers that need elevation, it embeds a `requireAdministrator` manifest and Windows shows a UAC prompt at launch — approve it to start the app.
5. To uninstall, use **Windows Settings → Apps → DORJ Desktop**, **Start Menu → DORJ → Uninstall DORJ**, or `Uninstall.exe` in the installation folder. User data under `%LOCALAPPDATA%\DORJ` is preserved unless removed manually.

### Portable ZIP (x64 or x86)

1. Download `DORJ-1.1.0-windows-<arch>-portable.zip` and `SHA256SUMS.txt`.
2. Verify the ZIP's SHA-256 hash before extracting.
3. Extract into a writable folder such as `%LOCALAPPDATA%\DORJ-App`. Keep `DORJ.exe`, `README.txt`, `LICENSE.txt`, `resources\`, `tools\`, and `licenses\` together.
4. Run `DORJ.exe` and approve the Windows UAC prompt.

### Local/Offline usage

1. Start DORJ and approve UAC.
2. Open **Local/Offline** in the navigation rail or press **F7**. No account, backend server, or internet connection is required.
3. Choose the folder containing your installation packages with the native folder picker.
4. Review the discovered candidates (icon, name, filename, version, publisher, type, path, status). Unknown executables require explicit confirmation before running.
5. Tick the applications you want and click **Install Selected**. Each checked package is processed sequentially through the shared installation engine and receives its own independent outcome (confirmed success, failure, manual verification required, inconclusive, or cancelled).
6. Local state is stored under `%LOCALAPPDATA%\DORJ\Local`.

> Archives (`.zip`, `.7z`, `.rar`) are skipped during Local/Offline folder discovery in 1.1.0 and listed with a reason; folder discovery handles `.exe`, `.msi`, and `.msp` candidates. The shared engine's ZIP/7z/RAR extraction is used for packages that the engine extracts, such as backend-delivered Online artifacts.

### Optional Online backend configuration

Online mode requires your own compatible DORJ backend reachable over HTTPS; no public server URL is configured in this build. From an elevated Command Prompt (or an interactive prompt where you can approve UAC):

```bat
DORJ.exe --set-server https://your-dorj-server.example
DORJ.exe --server https://your-dorj-server.example
```

Remote server URLs must use `https://`; plain `http://` is accepted only for loopback addresses (`127.0.0.1`, `localhost`, `::1`). `--set-server` saves the URL in `%LOCALAPPDATA%\DORJ\settings.json` and exits; `--server` saves it and starts the app. In 1.1.0 the login screen displays the configured server address as read-only. The `DORJ_API_BASE_URL` environment variable overrides the saved value for the current process without writing it to disk.

## Security

- **Verify downloads with SHA-256.** Compare each downloaded file against `SHA256SUMS.txt`:
  ```powershell
  Get-FileHash .\DORJ-1.1.0-windows-x64-setup.exe -Algorithm SHA256
  ```
  Or, with the package files and `SHA256SUMS.txt` in the same folder:
  ```bash
  sha256sum -c SHA256SUMS.txt
  ```
  The output must match the corresponding entry in `SHA256SUMS.txt`. Do not run packages from unofficial sources or with mismatched digests.
- **Binaries are NOT Authenticode-signed (`NotSigned`).** Windows may show an **Unknown Publisher** or **Windows SmartScreen** warning when downloading or running them. This release does not claim SmartScreen warnings are absent. Verify SHA-256 checksums before running. Authenticode signing may be introduced in a future release; no fake or self-signed certificate is used.
- **No secrets in release packages:** the released packages contain no databases, `.env` files, credentials, private keys, or backend secrets. The client has no baked-in backend URL in this release (`DORJ_DEFAULT_API_BASE_URL=""`). Only the public CA bundle `resources/cacert.pem` is included for HTTPS trust.
- **Transport and local safety:** TLS 1.2+ is enforced for remote servers via OpenSSL; Local/Offline folder scans never execute candidates or follow links/reparse points; unknown executables require confirmation; extraction validates paths and limits.

## System Requirements

- **Verified platform:** Windows 10 22H2 (build 19045) x64 host. The x64 and x86 builds were installed, uninstalled, and tested on this host (x86 under WOW64); a 32-bit Windows host was not available for verification.
- **UAC:** Administrator approval is required when launching `DORJ.exe` (embedded `requireAdministrator` manifest). The per-user setup installer does not require elevation.
- **Runtime:** No separate runtime is required; the C++17 runtime, wxWidgets 3.4.0, OpenSSL 3.0.22, and libcurl 8.24.0 are statically linked. Only standard Windows system DLLs are imported.
- **Disk:** A writable folder for portable use, or `%LOCALAPPDATA%` for per-user installation; logs, downloads, and extracted files use `%LOCALAPPDATA%\DORJ` and temporary storage.

### Platform limitations

- Windows 7 SP1, Windows 8, Windows 8.1, and Windows 11 are targeted by the legacy-compatible x86/x64 builds but are **not verified** on those operating systems in this release. Run them only if you understand they are unverified.
- Windows 11 ARM64 is not supported. This release provides x86 and x64 binaries only; x86/x64 emulation on ARM64 is unverified.
- Interactive UAC approval, elevated installer success paths, and automated packaged GUI click-through were not exercised on the non-elevated audit host (`CreateProcessW`/`ShellExecuteExW` return Win32 error `740` there). Manual verification on an interactive desktop is still required.

## Known Limitations

- **No public production Online backend:** DORJ 1.1.0 ships with an unconfigured backend URL. Online discovery, login/session flows, job/session delivery, and server-backed installs cannot operate until you configure a compatible DORJ HTTPS backend you run or are authorized to use. Local/Offline mode is independent and works without any backend.
- **Unsigned binaries:** All `DORJ.exe` builds and setup executables are `NotSigned`; expect possible Unknown Publisher/SmartScreen warnings.
- **Verified test platform only:** Runtime verification was limited to Windows 10 22H2 x64 (non-elevated session). Windows 7 SP1/8/8.1/11 and ARM64 are not verified, and ARM64 is unsupported.
- **Local/Offline scope:** Local folder discovery handles `.exe`, `.msi`, and `.msp` candidates; archives and unsupported files are listed as skipped with reasons. Interactive desktop GUI click-through remains to be manually verified after interactive UAC approval.
- **No public production deployment:** Persistent hosting, domain/DNS, public-CA TLS, backups, proxy body-size limits, and shared rate limiting are not provisioned or verified in this release.
- **Payments:** The backend payment provider is sandboxed (not a live payment gateway); billing features are not part of Local/Offline mode.
- **No auto-updater:** Updates are manual via future GitHub Releases.
- **Proprietary preview binaries:** Source code and backend deployment code are not included. See [LICENSE.txt](LICENSE.txt) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Verification Performed

- `SHA256SUMS.txt` validated against all four published packages: **4/4 OK**.
- Both portable ZIPs verified with 17 entries each and payloads matching the verified packages; no `.env`, database, or key material present.
- Silent Setup install/uninstall verified for x64 and x86: 18 installed files match payload plus `Uninstall.exe`, registry `DisplayVersion=1.1.0`, Start Menu shortcut created and removed, install folder/registry/uninstaller cleaned up.
- PE versions `1.1.0.0`; imports are Windows system DLLs only; Authenticode status `NotSigned`; security string scan clean; bundled extractor tools unmodified.
- Automated native x64/x86 unit/engine and real-install suites passed with 0 failures on Windows 10 22H2 x64 (final sequential run: x64 2189 / x86 2185 unit-engine checks; x64 319 / x86 319 real-install checks).

## Support and Feedback

Use the [GitHub Issues page](https://github.com/m-Researcher-Dev/dorj-view/issues) to report reproducible issues. See [SUPPORT.md](SUPPORT.md), [SECURITY.md](SECURITY.md), and [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md). Never post passwords, session tokens, private server addresses, or unredacted logs containing personal paths or secrets.
