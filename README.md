<div align="center">

<img src="assets/dorj-banner.svg" alt="DORJ — دورج | Smart Windows software distribution and installation" width="100%">

# DORJ Desktop

**A native Windows desktop application for discovering, downloading, and safely installing Windows software.**

`Version 1.1.0` · Windows x64 & x86 · Setup & Portable editions · Local/Offline mode

</div>

> [!IMPORTANT]
> **Publication status — published.** **DORJ Desktop 1.1.0** was published on **2026-12-27** and is available from the [DORJ 1.1.0 GitHub Release](https://github.com/m-Researcher-Dev/dorj-view/releases/tag/v1.1.0).
>
> **Online mode notice:** No public production DORJ HTTPS backend is operated for this release. Online mode requires a compatible DORJ HTTPS backend that you configure yourself. **Local/Offline mode works independently of any backend** and requires no account, server, or network connection. This repository is the official public download and documentation page. Application source code, backend source code, databases, secrets, and infrastructure are not distributed here.

---

## Overview

**DORJ** (دورج — "box" or "package") is a native C++17 / wxWidgets Windows desktop client with a safeguarded installation engine. It keeps a Persian-first, right-to-left interface while giving users two ways to work:

- **Local/Offline mode** — discover and install software already present in a folder on your PC, with no account or backend.
- **Online mode** — connect to a compatible DORJ HTTPS backend for server-driven recommendations, job orchestration, verified downloads, and installation checkpoints. **No public production DORJ backend is operated for this release.**

The client supports both **x64** and **x86** Windows targets and is distributed in two editions: a per-user **Setup installer** and a **Portable ZIP**.

### Key features

- **Local/Offline folder discovery (F7):** choose a folder with the native folder picker. DORJ safely scans only the selected folder, reads metadata and embedded icons without executing packages, and lists candidates with icon, name, filename, version, publisher, type, path, and status.
- **Multi-select sequential installation:** tick one or more candidates and choose **Install Selected**. Each checked item is processed sequentially through the shared installation engine with its own progress and result; a failure does not abort the remaining items, and an unknown-EXE confirmation pauses only that item.
- **Safe installation engine:** silent-install recipes for MSI, Inno Setup, NSIS, and WiX Burn packages, interactive fallback for unknown installers, operational checks for duplicates, and post-install Windows uninstall-registry verification. Real-install coverage in 1.1.0 includes per-user MSI and NSIS fixtures and the interactive GUI fallback path.
- **Archive handling:** a built-in safe ZIP extractor with path-traversal, symlink, and decompression-bomb protections; bundled unmodified **7-Zip Extra 26.06** (`7za.exe`) and **RARLAB UnRAR 7.30** (`UnRAR.exe`) for 7z and RAR archives.
- **Honest outcome reporting:** confirmed success, success with reboot required, confirmed failure, manual verification required, inconclusive, user-interaction, and cancelled states are reported distinctly. DORJ does not force success or failure when post-install evidence is absent.
- **Online request modes (backend required):** *"Suitable for my computer"* and *"Based on my description"* request flows, recommendations, job/session handling, verified downloads, and allow-listed Decision Engine actions with pause/resume/cancel.
- **Robust downloads:** resumable `.part` downloads with retries, Content-Length and SHA-256 checks, HTTPS enforcement for remote servers, and final-URL validation after redirects.
- **Native, self-contained client:** static C++ runtime, wxWidgets 3.4.0, OpenSSL 3.0.22, and libcurl 8.24.0. No .NET, Python, Electron, WebView2, or Visual C++ redistributable is required.
- **Persian-first UI:** right-to-left Persian interface with the bundled Vazirmatn font; Online requests accept Persian or English text.

---

## Release status and downloads

**DORJ Desktop 1.1.0 is published** on the [DORJ 1.1.0 GitHub Release](https://github.com/m-Researcher-Dev/dorj-view/releases/tag/v1.1.0) (2026-12-27). All official downloads are attached to that release. See [docs/RELEASE-PROCESS.md](docs/RELEASE-PROCESS.md) for the release policy and verification record.

Do not download DORJ packages from unofficial sources.

### Published 1.1.0 release assets

| File | Architecture | Edition | Size (bytes) |
| --- | --- | --- | ---: |
| [DORJ-1.1.0-windows-x64-setup.exe](https://github.com/m-Researcher-Dev/dorj-view/releases/download/v1.1.0/DORJ-1.1.0-windows-x64-setup.exe) | 64-bit (x64) | Setup installer | 7,273,003 |
| [DORJ-1.1.0-windows-x64-portable.zip](https://github.com/m-Researcher-Dev/dorj-view/releases/download/v1.1.0/DORJ-1.1.0-windows-x64-portable.zip) | 64-bit (x64) | Portable ZIP | 9,496,057 |
| [DORJ-1.1.0-windows-x86-setup.exe](https://github.com/m-Researcher-Dev/dorj-view/releases/download/v1.1.0/DORJ-1.1.0-windows-x86-setup.exe) | 32-bit (x86) | Setup installer | 7,398,322 |
| [DORJ-1.1.0-windows-x86-portable.zip](https://github.com/m-Researcher-Dev/dorj-view/releases/download/v1.1.0/DORJ-1.1.0-windows-x86-portable.zip) | 32-bit (x86) | Portable ZIP | 9,540,534 |
| [`SHA256SUMS.txt`](SHA256SUMS.txt) | — | SHA-256 manifest for the four files above | 402 |

The release contains exactly these five assets. The verified checksum manifest is also available in this repository at [SHA256SUMS.txt](SHA256SUMS.txt). It lists the exact SHA-256 digests of the four packages; the release notes include the same digests for review.

### Which edition should I choose?

| Edition | Installation | Best for |
| --- | --- | --- |
| **Setup installer** (`setup.exe`) | Per-user installation into `%LOCALAPPDATA%\Programs\DORJ`; creates Start Menu shortcuts and registers **DORJ Desktop** in Windows Settings → Apps; includes an uninstaller. The installer itself does **not** require administrator elevation. | Most users who want a normal installed application. |
| **Portable ZIP** (`portable.zip`) | Extract into a writable folder (for example `%LOCALAPPDATA%\DORJ-App`) and run `DORJ.exe`. Keep `DORJ.exe`, `README.txt`, `LICENSE.txt`, `resources\`, `tools\`, and `licenses\` together. Remove the folder to remove the program. | Users who prefer no installer or want a self-contained folder. |

- **64-bit Windows (recommended on modern PCs):** choose **x64**.
- **32-bit Windows:** choose **x86**. The x86 build can also run on 64-bit Windows under WOW64, but x64 is recommended when available.
- Not sure? Open **Settings → System → About** and check **System type**.

> **UAC at launch:** `DORJ.exe` embeds a `requireAdministrator` manifest because installation operations may need administrative rights. Windows therefore shows a **User Account Control (UAC)** prompt every time you launch DORJ. Launch from the Start Menu or File Explorer and approve the prompt. Launching `DORJ.exe` directly from a non-elevated script returns Win32 error `740` by design. The per-user Setup installer itself installs without elevation.

### SHA-256 verification

Always verify downloaded files before running them. In a folder containing the downloaded package and `SHA256SUMS.txt`:

```powershell
# PowerShell: compare the output with the matching line in SHA256SUMS.txt
Get-FileHash .\DORJ-1.1.0-windows-x64-setup.exe -Algorithm SHA256
```

```bash
# Git Bash / MSYS2 / a shell with sha256sum (place SHA256SUMS.txt beside the packages)
sha256sum -c SHA256SUMS.txt
```

The reported digest must match the corresponding line in [SHA256SUMS.txt](SHA256SUMS.txt). Do not run a package if the digest does not match or if it came from an unofficial source.

### Installation quick start

**Setup edition**

1. Download the Setup file and `SHA256SUMS.txt`, then verify the digest.
2. Run `DORJ-1.1.0-windows-<arch>-setup.exe`. It installs for the current user into `%LOCALAPPDATA%\Programs\DORJ`.
3. Launch **DORJ Desktop** from the Start Menu and approve the UAC prompt.
4. Uninstall via **Windows Settings → Apps → DORJ Desktop**, **Start Menu → DORJ → Uninstall DORJ**, or `Uninstall.exe` in the install folder. User data in `%LOCALAPPDATA%\DORJ` is intentionally preserved; delete it manually for a complete cleanup.

**Portable edition**

1. Download the Portable ZIP and `SHA256SUMS.txt`, then verify the ZIP's digest.
2. Extract the ZIP to a writable folder such as `%LOCALAPPDATA%\DORJ-App`; keep the extracted folder structure intact.
3. Run `DORJ.exe` and approve the UAC prompt.
4. Delete the extracted folder to remove the portable copy; optionally remove `%LOCALAPPDATA%\DORJ`.

See [docs/INSTALLATION.md](docs/INSTALLATION.md) for full instructions and [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) if anything fails.

---

## Local/Offline mode

**Local/Offline mode works without an account, backend server, or internet connection.** After launching DORJ, open **Local/Offline** from the navigation rail or press **F7**.

1. Choose a folder containing your installation packages with the native folder picker.
2. DORJ scans **only that folder** with bounded limits (default maximum depth 3, 300 files, and 2,000 directories). It refuses UNC/network paths, drive roots, protected/system directories, and links/reparse points, and skips uninstallers, scripts, archives, and unsupported file types with an explicit reason.
3. Recognized `.exe` installers and `.msi`/`.msp` packages are listed with their icon, product name, filename, version, publisher, type/classification, path, and status. Metadata and embedded icons are read without executing the files or using the network.
4. Review the list. Unknown executables are not run automatically; DORJ asks for explicit confirmation first.
5. Tick the applications you want and click **Install Selected**. Each checked item is installed sequentially through the shared engine and reports its own outcome.
6. Local state is stored under `%LOCALAPPDATA%\DORJ\Local`. Local mode never contacts a backend, requires no account/session, and consumes no quota.

> **Archives in Local folder discovery:** archives (`.zip`, `.7z`, `.rar`) are listed as skipped during Local/Offline folder discovery in 1.1.0 and are not unpacked from the folder scan. The installation engine's built-in ZIP and bundled 7z/RAR extractors are used for package extraction in backend-delivered Online jobs.

Full workflow details: [docs/USER-GUIDE.md](docs/USER-GUIDE.md).

---

## Online mode (requires a compatible backend)

**Online mode does not work out of the box in this release.** No public production DORJ server is operated, and no backend URL is hardcoded into the client. Online mode requires a compatible DORJ HTTPS backend that you operate yourself or are authorized to use.

Online mode provides:

- Natural-language requests (Persian or English) with **"Suitable for my computer"** and **"Based on my description"** modes.
- Account login/session handling with DPAPI-protected session storage (`%LOCALAPPDATA%\DORJ\session.dat`).
- Server-driven recommendations, catalog resolution, job/task management, quotas, verified artifact downloads, and allow-listed installation steps with checkpoints and pause/resume/cancel support.
- The same native installation engine and honest post-install outcome reporting used by Local/Offline mode.

To point the client at your own backend, run from an elevated Command Prompt (or approve the UAC prompt):

```bat
DORJ.exe --set-server https://your-dorj-server.example
DORJ.exe --server https://your-dorj-server.example
```

- Remote server URLs must use `https://` (TLS 1.2+). Plain `http://` is accepted only for loopback hosts (`127.0.0.1`, `localhost`, `::1`) for local testing.
- `--set-server` saves the URL to `%LOCALAPPDATA%\DORJ\settings.json`; `--server` saves it and starts the app. In 1.1.0 the login screen displays the configured server address as read-only.
- The `DORJ_API_BASE_URL` environment variable overrides the saved URL for the current process without writing it to disk.
- The account/billing backend included in the product's development stack uses a sandbox payment provider, not a live payment gateway; billing features are not part of Local/Offline mode.

The production HTTPS backend, public domain/DNS, CA-validated TLS endpoint, persistence/backups, and production Online end-to-end verification are **not provisioned or verified in this release**. DORJ Desktop 1.1.0 is published for Local/Offline use and optional self-configured Online use with this limitation disclosed.

---

## Screenshots (DORJ Desktop 1.1.0)

<p align="center">
  <img src="screenshots/login.png" alt="DORJ Desktop 1.1.0 login screen with no backend configured" width="48%">
  <img src="screenshots/local-offline.png" alt="DORJ Desktop 1.1.0 Local/Offline scan showing a discovered DORJ setup package" width="48%">
</p>
<p align="center"><em>DORJ Desktop 1.1.0 Login screen (no backend configured) and Local/Offline folder scan showing a discovered DORJ 1.1.0 setup package.</em></p>

> **Capture note:** These are genuine **1.1.0** UI captures from a build compiled from the identical 1.1.0 source and resources with the launch manifest set to `asInvoker` so it could run in the non-elevated capture session; the published binaries retain the `requireAdministrator` manifest. The Local/Offline scan used a folder containing `DORJ-1.1.0-windows-x64-setup.exe`. Online account screens require a compatible backend; no public backend is provided.

---

## Security and Authenticode status

- **Verify SHA-256 first.** Every package can be checked against [SHA256SUMS.txt](SHA256SUMS.txt) before execution.
- **Binaries are unsigned.** All 1.1.0 executables and setup packages are **not Authenticode-signed (`NotSigned`)**. Windows may display an **Unknown Publisher** or **Windows SmartScreen** warning when downloading or running them. This release does **not** claim those warnings are eliminated. Only proceed after verifying the SHA-256 checksum and confirming the source. Authenticode signing may be introduced in a future release; no self-signed or fake certificate is used.
- **No fake infrastructure or embedded server URL:** the client's baked default backend URL is empty, and no production endpoint was invented for packaging. Security string scans of the release binaries found only upstream library documentation domains (`curl.se`, `docs.wxwidgets.org`, `gcc.gnu.org`).
- **No secrets in packages:** release packages contain no databases, `.env` files, API keys, server secrets, private keys, or private certificates (only the public `resources/cacert.pem` CA trust bundle). The application has no telemetry or analytics SDK.
- **Transport security:** remote connections require HTTPS with OpenSSL 3.0.22 (TLS 1.2 floor) and the bundled CA bundle; redirects are validated.
- **Local safety:** folder scans never execute candidates or follow links/reparse points; unknown executables require confirmation; archive extraction validates paths and limits; only the selected candidates are installed.

Read [docs/SECURITY-AND-PRIVACY.md](docs/SECURITY-AND-PRIVACY.md) and report vulnerabilities responsibly via [SECURITY.md](SECURITY.md).

---

## System requirements and verified scope

- **Verified platform:** **Windows 10 22H2 (build 19045) x64**. The x64 and x86 builds were installed, uninstalled, and tested on this host (the x86 build under WOW64). This does not constitute verification on a 32-bit Windows installation.
- **Built/targeted but unverified:** Windows 7 SP1, Windows 8, Windows 8.1, and Windows 11 using the x86/x64 builds. These binaries target legacy-compatible Windows APIs, but those operating systems were not available for verification in this release.
- **Not supported:** Windows ARM64. No ARM64 build exists, and x86/x64 emulation on ARM64 is unverified.
- **Privileges:** Administrator approval via UAC is required at every `DORJ.exe` launch. The per-user Setup installer does not require elevation.
- **Runtime:** none required — C++ runtime, wxWidgets 3.4.0, OpenSSL 3.0.22, and libcurl 8.24.0 are statically linked; only standard Windows system DLLs are imported.
- **Disk:** a writable folder for portable use (or `%LOCALAPPDATA%` for the Setup edition), plus space for logs, downloads/extraction, and installed applications.
- **Packaged GUI caveat:** interactive UAC approval, elevated installer success paths, and automated click-through of the packaged GUI were not exercised on the non-elevated audit host (`CreateProcessW`/`ShellExecuteExW` returned error 740); manual verification on an interactive desktop is still required.

Full compatibility details: [docs/SYSTEM-REQUIREMENTS.md](docs/SYSTEM-REQUIREMENTS.md).

---

## Known limitations (1.1.0)

1. **No public production Online backend:** Online mode requires your own compatible HTTPS backend; the client has no baked server URL. Production Online backend verification remains pending, and Online features are not verified against a public service in this release.
2. **Unsigned binaries:** `NotSigned`; Unknown Publisher / SmartScreen warnings may appear; Authenticode signing is not available in this release.
3. **Verified OS/architecture scope only:** verified on Windows 10 22H2 x64 with x64 and x86 builds; Windows 7 SP1/8/8.1/11 and 32-bit Windows hosts are unverified; ARM64 is unsupported.
4. **Interactive UAC/GUI success path unverified in automation:** packaged launch returns Win32 error 740 in the non-elevated audit environment; manual desktop QA with UAC approval remains required.
5. **Local/Offline folder discovery** does not unpack archives and skips unsupported/ambiguous files with reasons; it handles `.exe`, `.msi`, and `.msp` candidates.
6. **No automatic updater:** update manually from future GitHub Releases.
7. **Payment/billing** is sandboxed in the development backend and is not part of Local/Offline mode.
8. **Proprietary binaries:** source code and backend deployment code are not included in this distribution.

---

## Documentation

- [Installation guide](docs/INSTALLATION.md) — Setup, Portable, first launch, Local/Offline, optional backend configuration, uninstall.
- [User guide](docs/USER-GUIDE.md) — Local/Offline and Online workflows, outcomes, and data locations.
- [System requirements & compatibility](docs/SYSTEM-REQUIREMENTS.md) — verified matrix, prerequisites, and limitations.
- [Security & privacy notes](docs/SECURITY-AND-PRIVACY.md) — package contents, TLS, privileges, privacy, and verification.
- [Troubleshooting](docs/TROUBLESHOOTING.md) — common errors (UAC 740, SmartScreen, server configuration, Local scan results).
- [Release notes](RELEASE_NOTES.md) — DORJ Desktop 1.1.0 changes, downloads, and limitations.
- [Changelog](CHANGELOG.md) — version history.
- [Release policy & verification](docs/RELEASE-PROCESS.md) — binary-only distribution policy, publication status, and verification notes.
- [Support](SUPPORT.md) · [Contributing](CONTRIBUTING.md) · [Security policy](SECURITY.md)
- [License](LICENSE.txt) · [Third-party notices](THIRD-PARTY-NOTICES.md) · [Full third-party license texts](licenses/)
- [Verified SHA-256 manifest](SHA256SUMS.txt)

Related project: [Nasb-Yar](https://github.com/m-Researcher-Dev/nasb-yar) — the previous-generation Windows software installer.

---

## License

DORJ Desktop binaries are distributed under a **proprietary preview license**: personal or internal evaluation is permitted, source code is not included or licensed, and redistribution of modified binaries is not permitted. See [LICENSE.txt](LICENSE.txt).

Third-party components retain their own licenses and notices — see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and the full texts in [`licenses/`](licenses/). The bundled `7za.exe` (7-Zip Extra 26.06) and `UnRAR.exe` (UnRAR 7.30) are unmodified extractor tools from their respective upstream projects.
