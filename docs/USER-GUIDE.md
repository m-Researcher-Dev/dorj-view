# User Guide — DORJ Desktop 1.1.0

DORJ Desktop is a native Persian-first Windows client with two independent workflows:

- **Local/Offline mode** — works with no account, no backend server, and no internet connection.
- **Online mode** — requires a compatible DORJ HTTPS backend configured by you; no public production server is provided in this release.

The window uses a right-to-left layout. The navigation rail contains the Online sections and the **Local/Offline** entry, which is available without signing in and has the keyboard shortcut **F7**.

## Local/Offline mode (F7)

Use Local/Offline mode to install software that is already stored in a folder on your computer.

1. Launch DORJ and approve the Windows UAC prompt.
2. Click **Local/Offline** in the navigation rail or press **F7**.
3. Click the browse/folder button and choose a folder with the native folder picker.
4. DORJ scans **only** the chosen folder. Default scan bounds are:
   - maximum depth: 3 levels;
   - maximum files: 300;
   - maximum directories: 2,000.
5. Review the discovered candidates. Each candidate row shows its icon, product name, filename, version, publisher, type/classification, path, and status. You can tick one or more checkboxes and use the select-all/clear controls.
6. Click **Install Selected**. Checked items are installed one after another, each with its own progress, phase, and final result. An item that fails does not abort later items.
7. Review each item's result. If an executable is not recognized as a known installer family, DORJ asks for confirmation before running it. Unknown-EXE confirmation pauses only that item.

### What the scan accepts and rejects

- **Supported candidates:** Windows executables (`.exe`), Windows Installer packages (`.msi`), and Windows Installer patches (`.msp`).
- **Safely rejected/skipped (with reasons):**
  - empty, missing, or non-folder selections;
  - UNC/network paths, drive roots, links/reparse points, protected/system directories, and system files;
  - uninstaller-looking executables, scripts, archives (`.zip`, `.7z`, `.rar`), empty files, unsupported package types, and files whose content signature does not match the extension;
  - entries beyond the depth/file/directory limits.
- **Metadata and icons** are read from PE version resources and MSI property tables without executing the candidates and without network access. If an icon cannot be extracted, a local generic fallback icon is used.
- **Archives are not unpacked during Local/Offline folder discovery in 1.1.0.** They are listed as skipped with a reason. The installation engine's built-in ZIP extractor and bundled 7-Zip/UnRAR tools are used when installing packages handled through archive extraction (for example, backend-delivered Online artifacts).

### Local installation outcomes

DORJ reports the actual result instead of forcing a simple success/failure:

| Outcome | Meaning |
| --- | --- |
| Confirmed success | Installer exited successfully and post-install verification found the expected uninstall-registry record. |
| Success, reboot required | Installer reported a success code that requires a Windows restart (for example `3010` or `1641`) and post-install validation is consistent. |
| Manual verification required (`verification_required`) | Installer exited with a success code, but no automatic uninstall-registry record could be confirmed. The UI asks you to verify the installation manually rather than guessing. |
| Inconclusive | Timeout or unknown outcome with no reliable evidence; not reported as a forced success or false failure. |
| Confirmed failure | Installer returned a mapped failure code or post-install validation failed/conflicted. |
| User interaction required | UAC/elevation or other interaction is required; the UI hands control back to you. |
| Cancelled | You cancelled the operation; unfinished queued items are marked cancelled. |

Pause pauses the active item. Cancel stops the current operation and marks unfinished items cancelled. If the GUI installer fallback is needed, only the active item's installer is retained for the manual handoff so later items can continue independently.

Local mode state is stored under `%LOCALAPPDATA%\DORJ\Local`. It never requires or contacts a backend, an account, a session, a quota, or a device-identity service.

## Online mode (requires your own backend)

**Online mode does not function without a reachable, compatible DORJ HTTPS backend.** The client has no baked-in server URL, and the project does not operate a public production server for this release.

### Configure a backend

Run from an elevated Command Prompt (or an interactive prompt where you can approve UAC):

```bat
DORJ.exe --set-server https://your-dorj-server.example
DORJ.exe --server https://your-dorj-server.example
```

- `--set-server <url>` writes the URL to `%LOCALAPPDATA%\DORJ\settings.json` and exits.
- `--server <url>` writes the URL and launches the app.
- Remote servers must use `https://`; plain `http://` is accepted only for loopback testing (`127.0.0.1`, `localhost`, `::1`).
- `DORJ_API_BASE_URL` overrides the saved URL for the current process only.
- On the 1.1.0 login screen, the configured server address is shown read-only.

### Online workflow

1. Configure a compatible backend and launch DORJ with UAC approval.
2. Sign in or create an account on the login screen. Online session tokens are stored DPAPI-protected in `%LOCALAPPDATA%\DORJ\session.dat`.
3. On the Home/New Request screen, enter a Persian or English request or application name and choose one of the two Online request modes:
   - **"Suitable for my computer"** — compatibility-oriented recommendation.
   - **"Based on my description"** — natural-language request interpretation.
4. Review the recommendation and add it to the task list (**Tasks** / **Jobs**).
5. Confirm delivery to move to the **Install workspace**. DORJ downloads the artifact to `%LOCALAPPDATA%\DORJ\downloads\<job>\`, verifies available size/SHA-256, extracts archives safely when needed, runs the planned allow-listed installer action, and reports progress and checkpoints.
6. Use the available pause/resume/cancel controls as shown. Some phases cannot be paused mid-process; the UI reports the actual state. Installer outcomes follow the same honest reporting model described above; timeout/unknown outcomes require manual verification instead of being silently treated as success.

The Online backend may query third-party software download sites as part of its service. This client does not host those sites and does not bundle any site credentials.

## Data locations

| Path | Purpose |
| --- | --- |
| `%LOCALAPPDATA%\DORJ\Local` | Local/Offline mode state (isolated from Online account data). |
| `%LOCALAPPDATA%\DORJ\logs\dorj.log` | Rotating diagnostic log (about 2 MB limit). Review and redact personal paths/tokens before sharing. |
| `%LOCALAPPDATA%\DORJ\settings.json` | Server URL saved by `--set-server`/`--server` (optional). |
| `%LOCALAPPDATA%\DORJ\session.dat` | DPAPI-protected Online session token (Online mode only). |
| `%LOCALAPPDATA%\DORJ\downloads\` | Downloaded packages in Online mode. |
| `%ProgramData%\Dorj\device_identity` | Shared installation/device identifier (Online/device flow). |

The Setup edition installs its program files under `%LOCALAPPDATA%\Programs\DORJ`. The Portable edition keeps program files in the folder where you extracted it. Uninstalling preserves `%LOCALAPPDATA%\DORJ` unless you delete it manually.
