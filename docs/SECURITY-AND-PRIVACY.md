# Security & Privacy Notes — DORJ Desktop 1.1.0

## Package contents

A published release package contains only the compiled client and its runtime/support files:

- `DORJ.exe` — native C++17/wxWidgets desktop client (static C++ runtime; static wxWidgets 3.4.0, OpenSSL 3.0.22, libcurl 8.24.0).
- `resources/` — Persian UI strings (`fa.json`), Vazirmatn font (SIL OFL 1.1), application icon, and the public CA bundle (`cacert.pem`).
- `tools/` — unmodified `7za.exe` (7-Zip Extra 26.06) and `UnRAR.exe` (RARLAB UnRAR 7.30) console extractors.
- `licenses/` — third-party notices and license texts.
- `README.txt`, `LICENSE.txt` — documentation and the proprietary preview license.
- Setup edition additionally installs `Uninstall.exe`.

## What the packages do NOT contain

- No DORJ application source code or backend source code.
- No database files, `.env` files, API keys, passwords, private keys, private certificates, admin credentials, or deployment scripts. Only the public CA trust bundle (`resources/cacert.pem`) is included.
- No telemetry or third-party analytics SDK.
- No hardcoded production backend URL: the client is built with an empty default (`DORJ_DEFAULT_API_BASE_URL=""`). A package string audit found only upstream library documentation domains (`curl.se`, `docs.wxwidgets.org`, `gcc.gnu.org`) in HTTPS URLs and no DORJ server URL.

## Authenticode signing status

**All 1.1.0 binaries and setup executables are unsigned (`NotSigned`).** No real code-signing certificate was available and no fake or self-signed certificate was used.

- Windows may display an **Unknown Publisher** or **Windows SmartScreen** warning when downloading or running DORJ. This release does not claim those warnings are absent.
- Always verify the file's SHA-256 digest against [SHA256SUMS.txt](../SHA256SUMS.txt) from the official GitHub Release before running it.
- If you distribute or mirror files, do not host modified packages under the DORJ name.
- Authenticode signing may be added in a future release using a real certificate; that would change hashes and require new checksums.

## Network and TLS behavior

- **Online mode only:** network requests are made only to the backend URL you configure and to package download URLs the backend returns for your jobs. **Local/Offline mode does not require or contact the backend** and works without an account.
- Remote server URLs must use `https://`; plain `http://` is accepted only for loopback hosts (`127.0.0.1`, `localhost`, `::1`) for local testing.
- HTTPS verification is enabled via OpenSSL 3.0.22 with a TLS 1.2 floor and the bundled `resources/cacert.pem` trust store (113 roots). Downloads validate the final effective URL after redirects; redirects to disallowed schemes or non-loopback plain HTTP fail.
- The client does not operate any public server and does not bundle third-party search-site credentials.

## Local security model

- **Safe Local/Offline folder scan:** only the folder selected with the native picker is scanned, with bounded depth/counts. UNC/network paths, drive roots, protected/system directories, links/reparse points, and system files are rejected or skipped. Files are inspected without executing them and without fetching icons from the network.
- **Explicit confirmation:** unknown executables require user confirmation before execution. Uninstaller-looking files, scripts, archives, and unsupported package types are skipped during folder discovery with reasons.
- **Batch independence:** only checked candidates are installed, sequentially. Each item has its own outcome; failures do not silently mark later items as succeeded. Outcomes such as `verification_required` and `inconclusive` are reported honestly.
- **Integrity and extraction:** downloads stream to `.part` files and are only renamed after completeness/hash verification. The built-in ZIP extractor validates paths/sizes and blocks traversal, symlinks, and decompression bombs; external 7-Zip/UnRAR processes validate listings before extraction. Existing verified duplicates can be reused.
- **Online session protection:** Online session tokens are stored DPAPI-protected in `%LOCALAPPDATA%\DORJ\session.dat`. User data and logs stay on your machine except for requests you initiate to your configured backend/download hosts.
- **Uninstall command validation:** uninstall commands discovered from the Windows registry are validated and handled read-only; DORJ does not fabricate uninstall commands.

## Elevation and UAC warning

`DORJ.exe` requests administrator privileges through its `requireAdministrator` manifest, and Windows shows a UAC prompt at launch. Any installer DORJ launches inherits elevated rights. Install only software from sources you trust, verify SHA-256 hashes first, and decline unexpected UAC prompts. The per-user Setup installer itself does not require elevation.

## Privacy and logs

- Local/Offline state is stored under `%LOCALAPPDATA%\DORJ\Local`.
- Logs are stored at `%LOCALAPPDATA%\DORJ\logs\dorj.log` and may contain local Windows paths or application names. Review and redact logs before posting them in a public issue.
- Never post passwords, session tokens, private backend addresses, or other secrets in public issues.

## Reporting a security vulnerability

Please follow [SECURITY.md](../SECURITY.md). Do not publish vulnerability details or exploit code in a public issue. Use GitHub's **Report a vulnerability** option in the repository's Security tab if available; otherwise open a minimal public issue asking the maintainer for a private reporting channel, without technical exploit details.
