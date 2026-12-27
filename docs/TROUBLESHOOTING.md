# Troubleshooting — DORJ Desktop 1.1.0

## Downloading the official release

DORJ Desktop 1.1.0 was published on the [DORJ 1.1.0 GitHub Release](https://github.com/m-Researcher-Dev/dorj-view/releases/tag/v1.1.0). Download packages only from that release and always verify SHA-256 against `SHA256SUMS.txt` before running them. Online mode requires a compatible self-configured HTTPS backend; no public production backend is provided. Do not use unofficial mirrors.

## "The requested operation requires elevation" (Win32 error 740)

**Cause:** `DORJ.exe` embeds a `requireAdministrator` manifest. Launching it from a non-elevated Command Prompt/PowerShell script via `CreateProcess` is refused with error `740` when Windows cannot show an interactive UAC prompt.

**Fix:** Launch **DORJ Desktop** from the Start Menu or File Explorer and approve the UAC prompt. Or run your terminal as Administrator first. This is expected security behavior, not a corrupted download.

## Windows SmartScreen: "Windows protected your PC" / Unknown Publisher

**Cause:** 1.1.0 executables and setup packages are unsigned (`NotSigned`). SmartScreen/Unknown Publisher warnings are possible.

**Fix:** Verify the file's SHA-256 with `Get-FileHash <file> -Algorithm SHA256` and compare it with [SHA256SUMS.txt](../SHA256SUMS.txt). Only if the file came from the official release and the digest matches, choose **More info → Run anyway**. This release does not claim SmartScreen warnings are absent.

## Login screen says the server is not configured

**Cause:** This build intentionally embeds no server URL, and no public DORJ server exists for this release.

**Fix:**

- For offline use, click **Local/Offline** or press **F7** — no server is required.
- For Online mode, configure your own compatible backend over HTTPS. Run from an elevated Command Prompt (or approve UAC):
  ```bat
  DORJ.exe --set-server https://your-dorj-server.example
  ```
  Remote URLs must use `https://`; plain `http://` is accepted only for loopback addresses. In 1.1.0 the login screen displays the configured server address read-only.

## Local/Offline folder is rejected or many files are skipped

**Causes and fixes:**

- **UNC/network folder, drive root, or protected/system folder:** choose a normal local subfolder such as one under Documents or Downloads. Scanning network shares and system directories is blocked by design.
- **Linked/reparse-point folder:** choose the real folder path instead of a junction/symlink.
- **Archives or unsupported file types:** `.zip`, `.7z`, `.rar`, scripts, uninstallers, and files whose content does not match their extension are listed as skipped with reasons during Local/Offline folder discovery in 1.1.0. Only `.exe`, `.msi`, and `.msp` candidates are eligible.
- **Scan limits:** default limits are 3 directory levels, 300 files, and 2,000 directories. Select a narrower folder if your folder exceeds these limits.
- **Unknown executable:** DORJ asks for confirmation before running an executable not recognized as a known installer family. Review the file path and source; decline if you do not trust it.

## An item in Local/Offline reports "manual verification required" or "inconclusive"

- **`verification_required`:** the installer exited successfully, but DORJ could not confirm the expected Windows uninstall-registry record automatically. Check **Settings → Apps** or the application itself to verify it installed; the UI asks you to confirm rather than guessing success or failure.
- **`inconclusive`:** the installer timed out or returned an outcome that could not be classified. Check whether the application installed, and check `%LOCALAPPDATA%\DORJ\logs\dorj.log`.
- **Independent batch results:** each checked item has its own result. One item failing or requiring confirmation does not mean later items failed; review each row/result. Unknown-EXE confirmation pauses only that item.

## "An installer is already running" / installation does not start

DORJ uses a named single-instance mutex for installer execution. Close any other running DORJ installation or third-party installer window and click **Retry** if available. Interactive installers for unknown EXEs may open behind other windows or show their own UAC prompt — check the taskbar.

## Antivirus flags `tools\7za.exe` or `tools\UnRAR.exe`

The bundled `tools/7za.exe` (7-Zip Extra 26.06) and `tools/UnRAR.exe` (RARLAB UnRAR 7.30) are unmodified upstream console tools included for archive extraction. Verify the entire package's SHA-256 matches `SHA256SUMS.txt`; if you want an independent check, submit the hashes/files to a multi-engine scanner yourself. Do not whitelist blindly or use packages from unofficial sources.

## Archive extraction fails (password / unsupported / corrupt)

- Confirm the archive is not truncated or corrupted and that the source matches the expected SHA-256 where available.
- Password-protected archives may prompt for a password; use the password from the archive's trusted source. Unsupported encryption/compression methods or malformed archives fail with an extraction error rather than being silently skipped.
- Local/Offline folder discovery does not unpack archives in 1.1.0; archive extraction applies to packages handled by the installation engine (such as Online-delivered artifacts).

## Online login or download fails

- Confirm `%LOCALAPPDATA%\DORJ\settings.json` contains a reachable URL and that it uses `https://` (plain `http://` is allowed only for loopback hosts).
- Check firewall/proxy rules for `DORJ.exe` and package download hosts. Corporate TLS-inspection proxies may require their root CA in the trust chain; the client uses the bundled `resources/cacert.pem` for HTTPS verification.
- There is no public DORJ production server in this release; Online mode cannot work until you configure a compatible backend you operate or are allowed to use.

## Where logs and data live

| Path | Contents |
| --- | --- |
| `%LOCALAPPDATA%\DORJ\logs\dorj.log` | Rotating diagnostic log (about 2 MB limit) |
| `%LOCALAPPDATA%\DORJ\Local\` | Local/Offline mode state |
| `%LOCALAPPDATA%\DORJ\settings.json` | Server URL saved by CLI (optional) |
| `%LOCALAPPDATA%\DORJ\session.dat` | DPAPI-protected Online session token (Online only) |
| `%LOCALAPPDATA%\DORJ\downloads\` | Downloaded packages (Online mode) |
| `%ProgramData%\Dorj\device_identity` | Shared device installation identifier |

When reporting an issue, include Windows version/build/architecture, Setup or Portable, Local/Offline or Online, whether UAC was approved, steps to reproduce, and relevant log lines **after redacting personal paths, usernames, tokens, and private server details**. Use [GitHub Issues](https://github.com/m-Researcher-Dev/dorj-view/issues).
