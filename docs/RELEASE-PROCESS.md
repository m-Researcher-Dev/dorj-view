# Release Policy & Verification — DORJ Desktop

This public repository is the official **binary distribution and user documentation** channel for DORJ Desktop. It intentionally contains no application source code, backend source code, databases, secrets, or executable binaries in Git history.

## Repository scope

- **Public (`m-Researcher-Dev/dorj-view`):** user documentation, screenshots, third-party license notices, version information, and the SHA-256 checksum manifest.
- **Binary downloads:** Setup and Portable packages are attached only to GitHub Releases. Git history contains documentation and metadata only; `.gitignore` blocks common binary/secret extensions.
- **Private:** DORJ application source, backend source, deployment configuration, production secrets, and operational infrastructure are not published here.

## Version 1.1.0 verification summary

The published 1.1.0 release assets are the four packages listed in [RELEASE_NOTES.md](../RELEASE_NOTES.md) plus [SHA256SUMS.txt](../SHA256SUMS.txt). They are attached to the [v1.1.0 GitHub Release](https://github.com/m-Researcher-Dev/dorj-view/releases/tag/v1.1.0).

Completed verification:

- **Checksums:** `SHA256SUMS.txt` verified against all four public packages (**4/4 OK**).
- **Package inspection:** both portable ZIPs have 17 entries each and match the verified payload; no `.env`, database, or key material present; only Windows system DLLs imported; PE FileVersion/ProductVersion `1.1.0.0`; Authenticode `NotSigned`; security string scan clean; bundled extractor tools unmodified.
- **Installer tests:** silent Setup install/uninstall verified for x64 and x86 (18 installed files match payload plus `Uninstall.exe`, registry `DisplayVersion=1.1.0`, Start Menu shortcut created and removed, folder/registry/uninstaller cleaned up).
- **Native client tests:** final automated x64/x86 unit-engine and real-install suites passed with 0 failures (Windows 10 22H2 x64 host; real-install suites run sequentially). Final counts: x64 2189 / x86 2185 unit-engine checks; 319 x64 / 319 x86 real-install checks.
- **Backend product validation (not distributed here):** backend regression suite 336 passed (271 test-only warnings) and functional smoke checks passed; Python dependency audit found no known vulnerabilities.
- **Platform matrix:** runtime verification limited to Windows 10 22H2 (build 19045) x64; x86 build tested under WOW64. No verification was performed on Windows 7 SP1, 8, 8.1, 11, a 32-bit Windows host, or ARM64.

## Publication status and gate (1.1.0)

**DORJ Desktop 1.1.0 was published on 2026-12-27** via the [v1.1.0 GitHub Release](https://github.com/m-Researcher-Dev/dorj-view/releases/tag/v1.1.0) after package verification and automated validation, following an explicit maintainer decision to publish the verified 1.1.0 build. The production Online backend gate below is **not satisfied**; the release is published with that limitation disclosed:

- **Production HTTPS backend missing:** no persistent production DORJ backend, public domain/DNS, public-CA TLS endpoint, persistent storage/backups, or production Online end-to-end verification exists. The client has an empty baked backend URL; no production URL was invented, and loopback/local test settings are not production infrastructure.
- **Gate status:** the production Online backend gate remains open. Online mode requires a compatible HTTPS backend configured by the user; Local/Offline mode is fully functional without any backend. Future Online-enabled releases should satisfy the gate above before claiming production Online availability.
- **Disclosed limitations (not hidden):** binaries are unsigned (`NotSigned`) and may show Unknown Publisher/SmartScreen warnings; Authenticode signing is optional and may be added later. Only Windows 10 22H2 x64 was verified; legacy OS versions, Windows 11, 32-bit Windows hosts, and ARM64 are unverified/unsupported as documented. Interactive UAC approval/elevated success paths and packaged GUI click-through remain to be manually verified on an interactive desktop.

## Release verification checklist

1. Confirmed changed files are documentation/metadata/screenshots only — no `.exe`, `.zip`, `.env`, database, key, log, or private configuration committed.
2. Confirmed the repository is public and the `v1.1.0` release contains exactly the four packages plus `SHA256SUMS.txt`.
3. Packages were built and verified before publication; any future binary change requires rebuilt packages, a refreshed `SHA256SUMS.txt`, and updated checksum references.
4. Verified all four packages against `SHA256SUMS.txt`, inspected package contents, and confirmed no secrets are present.
5. Verified links and Markdown rendering, and confirmed the published release assets match the checksum manifest.
6. Uploaded to GitHub Releases from the trusted release machine. The 1.1.0 release is published with the Online backend limitation disclosed above; future Online-enabled stable releases should publish only after the production backend gate is met.

## For users

- Download only from [GitHub Releases](https://github.com/m-Researcher-Dev/dorj-view/releases).
- Always compare SHA-256 digests with `SHA256SUMS.txt` before running a package; see [INSTALLATION.md](INSTALLATION.md).
- Treat unsigned binaries with care and never ignore a checksum mismatch.
- Local/Offline mode works without any backend; Online mode requires a compatible backend you configure yourself.
