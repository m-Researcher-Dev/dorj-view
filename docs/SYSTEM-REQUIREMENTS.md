# System Requirements & Compatibility — DORJ Desktop 1.1.0

## Verified platform

| Item | Status |
| --- | --- |
| Operating system | **Windows 10 Home Single Language 22H2 (build 19045) x64** — the only host used for runtime verification |
| x64 build | Tested on the verified host (package install/uninstall, unit/engine and real-install suites) |
| x86 build | Built and tested on the verified Windows 10 x64 host under WOW64; **not run on a 32-bit Windows host** |
| GUI launch | Automated packaged launch returned Win32 error `740` (elevation required) because the audit session was non-elevated; interactive UAC approval and GUI click-through require manual desktop verification |
| Authenticode | `NotSigned` for all 1.1.0 executables and setup packages |

## Requirements

- **Operating system:** Windows desktop. The binaries are built for x86/x64 Windows 7 SP1 and later, but only **Windows 10 22H2 x64** was verified. See the compatibility matrix below before using any other OS.
- **Architecture:**
  - **x64 build:** 64-bit x86-64 Windows (Intel/AMD). Recommended on 64-bit Windows.
  - **x86 build:** 32-bit x86 Windows; can also run on 64-bit Windows under WOW64.
  - **Windows ARM64:** not supported. No ARM64 build exists; x86/x64 emulation on ARM64 is unverified.
- **Privileges (important):**
  - `DORJ.exe` has an embedded `requireAdministrator` manifest and shows a **UAC** prompt at every launch. Approve it to run the app. Direct launch from a non-elevated script returns Win32 error `740` by design.
  - The per-user Setup installer installs into `%LOCALAPPDATA%\Programs\DORJ` and does not require administrator elevation.
  - Installers that request elevation open the standard Windows UAC prompt; declined or failed elevation is reported as an error, never as success.
- **Runtime:** none required. The C++17 runtime, wxWidgets 3.4.0, OpenSSL 3.0.22, and libcurl 8.24.0 are statically linked. Only standard Windows system DLLs are imported; no .NET, Python, Electron, WebView2, or Visual C++ redistributable is needed.
- **Disk:** a writable folder for the Portable edition (or `%LOCALAPPDATA%` for Setup), plus disk space for logs, downloaded packages, extraction, and the applications you install. The x64 `DORJ.exe` is 24,954,960 bytes and the x86 `DORJ.exe` is 24,421,037 bytes; portable ZIPs are about 9.5 MB each.
- **Display:** standard Windows desktop display; the UI uses a right-to-left Persian layout and scales with DPI settings.

## Compatibility matrix

| OS | x86 build | x64 build | Notes |
| --- | --- | --- | --- |
| **Windows 10 22H2 (19045) x64 host** | Tested under WOW64 (unit/engine + real-install suites) | **Verified** (package tests + unit/engine + real-install suites) | Interactive UAC/GUI success path pending manual desktop QA |
| Windows 10 32-bit host | Unverified | Not applicable | No 32-bit OS host available |
| Windows 7 SP1 | Built/targeted — unverified | Built/targeted — unverified | Legacy-compatible PE subsystem and static libraries are used, but not executed on this OS |
| Windows 8 / 8.1 | Built/targeted — unverified | Built/targeted — unverified | The UI may show an informational out-of-support notice; not verified on this OS |
| Windows 11 | Built/targeted — unverified (x86 under WOW64 / x64) | Built/targeted — unverified | No Windows 11 host/VM available |
| Windows ARM64 | Not supported | Not supported | No ARM64 build; emulation unverified |

## Transport and dependencies

- **TLS:** OpenSSL 3.0.22 static, TLS 1.2 floor; the bundled public CA trust store is `resources/cacert.pem` (113 roots, matching the certifi 2026.11.20 certificate set).
- **Remote backend URLs:** must be `https://`. Plain `http://` is accepted only for loopback hosts (`127.0.0.1`, `localhost`, `::1`) for local testing.
- **Bundled extractors:** `tools/7za.exe` (7-Zip Extra 26.06, unmodified) and `tools/UnRAR.exe` (RARLAB UnRAR 7.30, built for x64/x86). They are separate extractor processes; no system 7-Zip or WinRAR installation is required.
- **Tested install families:** MSI, NSIS, and the interactive GUI fallback were exercised with real fixtures. Inno Setup and WiX Burn recipe handling exists in the engine but was not verified with third-party fixtures in this release.
- **Not verified:** Windows 7 SP1/8/8.1/11 execution, 32-bit Windows host execution, Windows ARM64, interactive UAC approval and elevated installer success paths, and packaged GUI click-through.

For full evidence and limitations, see [RELEASE_NOTES.md](../RELEASE_NOTES.md) and [docs/RELEASE-PROCESS.md](RELEASE-PROCESS.md).
