# DORJ Desktop 1.1.0 — Third-party dependencies and licenses

`DORJ.exe` statically links the libraries below. Their license texts are shipped in
`licenses/` inside each release package (`wxWidgets-licence.txt`, `OpenSSL-LICENSE.txt`,
`curl-COPYING`) together with this document.

## 1. Linked into DORJ.exe

| Component | Version | License | Usage in DORJ | Obligations |
| --- | --- | --- | --- | --- |
| **wxWidgets** | 3.4.0 (static: `wxbase34u`, `wxmsw34u_core`, bundled `wxpng`, `wxjpeg`, `wxtiff`, `wxwebp`, `wxwebpdemux`, `wxsharpyuv`, `wxzlib`, `wxregexu`) | wxWindows Library Licence 3.1 (LGPL-2.0+ with the wxWindows exception) | GUI framework: windows, controls, sizers, fonts, event loop | Ship the licence text and notice of use; allow relinking (wxWindows exception permits static linking without releasing DORJ's own source) |
| **OpenSSL** | 3.0.22 (static: `libssl.a`, `libcrypto.a`) | Apache License 2.0 (OpenSSL 3.x) | TLS 1.2+ transport for libcurl, certificate verification | Ship `LICENSE.txt` (Apache-2.0) and preserve notices |
| **libcurl** | 8.24.0 (static: `libcurl.a`, built with OpenSSL, without zlib/brotli/zstd/libpsl/IDN/SSH/HTTP2) | curl license (MIT-like) | HTTP/HTTPS client, resumable downloads | Ship `COPYING` |
| **Vazirmatn** | font file `resources/Vazirmatn.ttf` (v33.x, from `shared/design-system/assets`) | SIL Open Font License 1.1 | Persian UI typeface | Ship the font with its copyright/license notice; font may be bundled and redistributed, not sold by itself |
| **Mozilla CA bundle** | `resources/cacert.pem` (curl.se CA extract, 113 roots; identical certificate set to certifi 2026.11.20) | Mozilla Public License 2.0 (for the bundle extraction); the certificates themselves are public data | Trust store for HTTPS verification | Ship as data file; no code linkage |

Bundled third-party code inside wxWidgets (`libpng`, `libjpeg`, `libtiff`, `libwebp`,
`zlib`, `pcre2`-derived regex, `nanosvg`/`lunasvg` if enabled) carries its own permissive
licenses (zlib, libpng, IJG, BSD-style, MIT) and is documented in the wxWidgets
distribution (`docs/licence.txt`, `3rdparty/*`). DORJ links only the base and core
libraries; image handlers are part of `wxmsw34u_core` because wxWidgets compiles them in.

## 2. Build-time and test-time only (not shipped)

| Component | Version | License | Role |
| --- | --- | --- | --- |
| winlibs MinGW-w64 GCC | 16.2.0 (msvcrt, POSIX threads, SEH) | GPL-3.0 with GCC Runtime Library Exception; MinGW-w64 runtime is Zope/BSD-style | Compiler, linker, `windres` |
| CMake | 4.4.3 | BSD-3-Clause | Build configuration |
| Ninja | 1.13.2 | Apache-2.0 | Build executor |
| Strawberry Perl (portable) | 5.42.3 | Artistic-2.0 / GPL | OpenSSL `Configure` only |
| Python | 3.13 | PSF License | Packaging script and backend test harness |
| FastAPI / uvicorn / pytest | per `requirements.txt` | MIT / BSD / Apache-2.0 | Backend and E2E test harness only |

## 3. Platform components (not redistributed)

`DORJ.exe` imports only Windows system DLLs (`KERNEL32`, `USER32`, `GDI32`, `ADVAPI32`,
`SHELL32`, `SHLWAPI`, `COMCTL32`, `CRYPT32`, `bcrypt`, `WS2_32`, `ole32`, `OLEAUT32`,
`OLEACC`, `UxTheme`, `VERSION`, `WINSPOOL.DRV`, `MSIMG32`, `gdiplus`, `comdlg32`, `msvcrt`).
They are part of the operating system and are not redistributed.

## 4. What DORJ Desktop itself does not include

* No WebView2 runtime, no Chromium, no Electron/Tauri runtime, no Node.js, no Python.
* No GPL/LGPL-only components outside the wxWindows exception.
* No telemetry or third-party analytics SDK.


## 5. DORJ Desktop 1.1.0 additions

| Component | Version | License | Usage in DORJ | Obligations |
| --- | --- | --- | --- | --- |
| **zlib** (vendored subset, `third_party/zlib/`) | 1.3.2 | zlib License (permissive, MIT-like) | In-process DEFLATE decompression and CRC-32 for the built-in ZIP extractor | Ship the license text (`licenses/zlib-LICENSE.txt` in the package) and do not misrepresent the origin; no source disclosure required |
| **7-Zip Extra `7za.exe`** (bundled, `tools/7za.exe` per arch) | 26.06 (x64 and x86 from 7-zip.org 7z2606-extra; built 2026-11-06) | LGPL-2.1+ with BSD-3-Clause/BSD-2-Clause parts | External console extractor for `.7z` and `.rar` archives, invoked as a separate process | Ship `licenses/7-Zip-LICENSE.txt`; the tool is unmodified. Source is available from 7-zip.org; LGPL permits distribution in this form |
| **RARLAB UnRAR** (bundled, `tools/UnRAR.exe` per arch) | 7.30 (official `unrarsrc-7.3.3` source, both x64 and x86, cross-built as static console binaries with MinGW-w64 GCC 16.2.0) | UnRAR freeware license (source-available; may be freely distributed and bundled; may not be used to build a RAR-compatible archiver) | External console extractor for `.rar` archives (RAR4/RAR5, multi-volume, encrypted), invoked as a separate process | Ship `licenses/UnRAR-license.txt` with the full license text; the tool is separate from DORJ and unmodified in function except the MinGW `-static` build flags for standalone distribution |
