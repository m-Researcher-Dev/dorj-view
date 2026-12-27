# Changelog

All notable user-visible changes to DORJ Desktop are documented here. Dates use ISO format (YYYY-MM-DD).

## [1.1.0] - 2026-12-27

Version 1.1.0 packages were published on [GitHub Releases](https://github.com/m-Researcher-Dev/dorj-view/releases/tag/v1.1.0) on 2026-12-27. The release includes all four Windows packages, the verified checksum manifest, and documentation with genuine 1.1.0 Login and Local/Offline screenshots. Production Online backend verification remains pending and is disclosed below; Online mode requires a compatible self-operated HTTPS backend. See [RELEASE_NOTES.md](RELEASE_NOTES.md).

### Added
- **Local/Offline mode (navigation rail or F7):**
  - Native folder picker (`wxDirDialog`) selecting a single folder; bounded safe scan of only that folder (default depth 3, 300 files, 2,000 directories), with rejection/skipping of UNC/network paths, drive roots, system/protected directories, links/reparse points, system files, scripts, archives, uninstallers, empty files, and unsupported package types with explicit reasons.
  - Candidate metadata (PE version resources / MSI property tables) and embedded icon extraction without executing candidates or using the network; local generic fallback icon.
  - Candidate list displaying icon, name, filename, version, publisher, type/classification, path, and status; checkbox multi-select with **Install Selected**.
  - Sequential per-item installation through the shared `InstallationEngine` using a fresh installer per item, with independent progress and outcomes; unknown executables require explicit confirmation; failures do not abort later items; cancellation marks unfinished items cancelled.
  - Fully backend-independent local state under `%LOCALAPPDATA%\DORJ\Local` (no account, session, backend URL, job, quota, or backend process).
- **Honest installation outcome model:**
  - Distinct states for confirmed success, success with reboot required, confirmed failure, `verification_required` (successful installer exit without automatic registry evidence), `inconclusive` (timeout/unknown), `needs_user_interaction`, and cancelled.
  - GUI reporting and manual-verification flow for unconfirmed outcomes; no forced false success or false failure; Online API status values remain `success | failure | timeout`.
- **Installation engine and artifact handling:**
  - Resumable `.part` downloads with HTTP Range resume, bounded retries, Content-Length and SHA-256/size verification, and post-redirect URL policy validation.
  - Built-in safe ZIP extractor (stored/deflate, ZipCrypto password support, CRC/size checks, path-traversal/symlink/decompression-bomb protections).
  - Bundled unmodified 7-Zip Extra **26.06** (`tools/7za.exe`) and RARLAB UnRAR **7.30** (`tools/UnRAR.exe`) for 7z/RAR archives, with list-first validation and post-extraction checks.
  - Silent-install recipes for MSI, Inno Setup, NSIS, and WiX Burn packages; interactive GUI fallback for unknown installer types; single-instance mutex; post-install uninstall-registry verification and duplicate-install guard.
- **Release and distribution metadata:** published public packages (Setup EXE and Portable ZIP for x64/x86), verified `SHA256SUMS.txt`, third-party license files, and updated public documentation with genuine 1.1.0 Login and Local/Offline screenshots.
- **Per-user NSIS setup installer** (x64/x86): installs to `%LOCALAPPDATA%\Programs\DORJ`, creates Start Menu shortcuts, registers **DORJ Desktop** with DisplayVersion `1.1.0`, and includes a clean uninstaller; setup itself requires no elevation.

### Changed
- Application/native/package version consistently `1.1.0`; PE `FileVersion`/`ProductVersion` `1.1.0.0`.
- Client default backend URL is empty (no loopback or production URL baked in); remote servers require HTTPS; login screen shows the configured server address read-only; `--set-server`/`--server` and `DORJ_API_BASE_URL` remain supported.
- Static dependencies upgraded: OpenSSL 3.0.22, libcurl 8.24.0, 7-Zip Extra 26.06, UnRAR 7.30, Vazirmatn font, Mozilla CA bundle equivalent to certifi 2026.11.20.
- Public documentation reorganized around the binary-only distribution repository (public downloads via GitHub Releases; source and backend remain private).

### Security and verification
- Published packages verified: `SHA256SUMS.txt` 4/4 OK; portable ZIPs 17 entries each; setup silent install/uninstall verified x64/x86; no `.env`, database, or key material; system-DLL-only imports; Authenticode `NotSigned`; security string scan clean; bundled extractor tools unmodified.
- Final automated validation on Windows 10 22H2 x64: native x64 **2189** / x86 **2185** unit-engine checks passed, x64/x86 real-install **319** each passed, backend regression **336 passed** (with 271 test-only warnings), backend functional smoke passed, and Python dependency audit reported no known vulnerabilities.

### Known limitations
- No public production backend URL exists; Online mode requires a self-operated compatible HTTPS backend. Production HTTPS Online end-to-end verification remains pending; the 1.1.0 release was published with this limitation disclosed rather than claiming production Online availability.
- Binaries are unsigned (`NotSigned`); Unknown Publisher/SmartScreen warnings may appear. Authenticode signing is optional for this release and planned as future hardening.
- Runtime verified on Windows 10 22H2 x64 only (x64 and x86 builds); Windows 7 SP1/8/8.1/11 and 32-bit Windows hosts are unverified; Windows ARM64 is unsupported/unverified.
- Interactive UAC approval, elevated installer success paths, and automated packaged GUI click-through were not verified on the non-elevated audit host (error `740`); manual interactive desktop QA remains required.
- Local/Offline folder discovery does not unpack archives; `.exe`, `.msi`, and `.msp` candidates are supported. No auto-updater; payment provider remains sandboxed.

## [1.0.0] - 2026-12-20 (internal baseline; not published)

Initial native C++17 / wxWidgets 3.4 desktop client baseline, used for internal QA only and never published as a GitHub Release:
- Persian-first UI, login/session with DPAPI token storage, Online recommendations, task list, install workspace, apps view, and account view.
- Online server-driven orchestration with checkpoints, pause/resume/cancel, and initial download/installation flow.
- Initial x64/x86 portable packaging; Windows 10 22H2 x64 test host.
