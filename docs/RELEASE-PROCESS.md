# Release Policy & Verification — DORJ Desktop

This public repository is the official **binary distribution and user documentation** channel for DORJ Desktop. It intentionally contains no application source code, backend source code, databases, secrets, or executable binaries in Git history.

## Repository scope

- **Public (`m-Researcher-Dev/dorj-view`):** user documentation, screenshots, third-party license notices, version information, and the SHA-256 checksum manifest.
- **Binary downloads:** Setup and Portable packages are attached only to GitHub Releases. Git history contains documentation and metadata only; `.gitignore` blocks common binary/secret extensions.
- **Private:** DORJ application source, backend source, deployment configuration, production secrets, and operational infrastructure are not published here.

## Version 1.1.0 verification summary

The prepared 1.1.0 release assets are the four packages listed in [RELEASE_NOTES.md](../RELEASE_NOTES.md) plus [SHA256SUMS.txt](../SHA256SUMS.txt).

Completed verification:

- **Checksums:** `SHA256SUMS.txt` verified against all four public packages (**4/4 OK**).
- **Package inspection:** both portable ZIPs have 17 entries each and match the verified payload; no `.env`, database, or key material present; only Windows system DLLs imported; PE FileVersion/ProductVersion `1.1.0.0`; Authenticode `NotSigned`; security string scan clean; bundled extractor tools unmodified.
- **Installer tests:** silent Setup install/uninstall verified for x64 and x86 (18 installed files match payload plus `Uninstall.exe`, registry `DisplayVersion=1.1.0`, Start Menu shortcut created and removed, folder/registry/uninstaller cleaned up).
- **Native client tests:** final automated x64/x86 unit-engine and real-install suites passed with 0 failures (Windows 10 22H2 x64 host; real-install suites run sequentially). Final counts: x64 2189 / x86 2185 unit-engine checks; 319 x64 / 319 x86 real-install checks.
- **Backend product validation (not distributed here):** backend regression suite 336 passed (271 test-only warnings) and functional smoke checks passed; Python dependency audit found no known vulnerabilities.
- **Platform matrix:** runtime verification limited to Windows 10 22H2 (build 19045) x64; x86 build tested under WOW64. No verification was performed on Windows 7 SP1, 8, 8.1, 11, a 32-bit Windows host, or ARM64.

## Current publication gate (1.1.0)

**The 1.1.0 stable release has NOT been published.** The packages and checksum manifest are prepared and verified; publication is intentionally withheld until the following mandatory gate is satisfied:

- **Production HTTPS backend missing:** no persistent production DORJ backend, public domain/DNS, public-CA TLS endpoint, persistent storage/backups, or production Online end-to-end verification exists. The client has an empty baked backend URL; no production URL was invented, and loopback/local test settings are not production infrastructure.
- **Required before publication:** provision and deploy a persistent production HTTPS backend with backups, configure the client's verified endpoint, update documentation/release notes to reflect actual production availability, verify production `/health`/`/ready`, account/login, Online request modes, job/session delivery, verified download/install and restore drill from the native Windows client, then refresh checksums and re-verify all uploaded release assets before publishing.
- **Disclosed limitations (not hidden):** binaries are unsigned (`NotSigned`) and may show Unknown Publisher/SmartScreen warnings; Authenticode signing is optional and may be added later. Only Windows 10 22H2 x64 was verified; legacy OS versions, Windows 11, 32-bit Windows hosts, and ARM64 are unverified/unsupported as documented. Interactive UAC approval/elevated success paths and packaged GUI click-through remain to be manually verified on an interactive desktop.

## Pre-publication checklist

1. Verify all changed files are documentation/metadata only — no `.exe`, `.zip`, `.env`, database, key, log, or private configuration committed.
2. Confirm the repository remains public and the draft release is still unpublished.
3. Rebuild or sign packages if any binary changes; refresh `SHA256SUMS.txt` and update every checksum reference in documentation.
4. Verify all four packages against `SHA256SUMS.txt`, inspect package contents, and confirm no secrets are present.
5. Verify links and Markdown rendering, and confirm the published release contains exactly the four packages plus `SHA256SUMS.txt`.
6. Upload to GitHub Releases only from a trusted release machine; publish as stable only after the production backend gate above is met.

## For users

- Download only from [GitHub Releases](https://github.com/m-Researcher-Dev/dorj-view/releases).
- Always compare SHA-256 digests with `SHA256SUMS.txt` before running a package; see [INSTALLATION.md](INSTALLATION.md).
- Treat unsigned binaries with care and never ignore a checksum mismatch.
- Local/Offline mode works without any backend; Online mode requires a compatible backend you configure yourself.
