# Security Policy

## Supported versions

| Version | Supported |
| --- | --- |
| DORJ Desktop 1.1.0 (prepared; not yet published) | Best-effort security fixes |
| Older internal 1.0.x builds | Not supported |
| Unofficial or modified builds | Not supported |

## Reporting a vulnerability

Please **do not** open a public issue with vulnerability details, exploit code, or proof-of-concept steps that could put users at risk.

Preferred options:

1. Use GitHub's **Security → Report a vulnerability** (GitHub Security Advisories) on [m-Researcher-Dev/dorj-view](https://github.com/m-Researcher-Dev/dorj-view) if private vulnerability reporting is available for this repository.
2. If private reporting is unavailable, open a minimal public issue titled **Security contact request** that asks the maintainer for a private reporting channel. Do **not** include technical details or reproduction steps in that public issue.

Once a private channel is established, include:

- affected DORJ version (`1.1.0`), package type (x64/x86, Setup or Portable), and Windows version/architecture;
- a concise description of the impact and the component involved;
- minimal, safe reproduction steps or a proof of concept;
- any relevant logs or screenshots with secrets, tokens, personal paths, and private server details removed.

Please allow reasonable time for investigation and a fix before any public disclosure. Never test third-party systems or services without permission, and never access, modify, or retain other users' data.

## Scope

**In scope:**

- The distributed Windows desktop binaries and packages (`DORJ.exe`, setup executables, portable ZIPs, bundled extractor invocation/configuration, installer/uninstaller behavior).
- The SHA-256 manifest and documentation in this public distribution repository.

**Out of scope:**

- Attacks requiring physical access to an already-compromised administrator account.
- Vulnerabilities in third-party software download sites or third-party applications DORJ installs.
- Private backend infrastructure that is not publicly deployed or accessible.
- Modified or unofficial builds not downloaded from the official GitHub Releases page.

## Before downloading

Verify every package's SHA-256 digest against [SHA256SUMS.txt](SHA256SUMS.txt), and note that 1.1.0 binaries are unsigned (`NotSigned`) and may trigger Windows SmartScreen/Unknown Publisher warnings. See [docs/SECURITY-AND-PRIVACY.md](docs/SECURITY-AND-PRIVACY.md).
