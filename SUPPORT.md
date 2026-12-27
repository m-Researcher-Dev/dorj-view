# Support

## Where to get help

- **Documentation:** start with the [README](README.md#documentation), [installation guide](docs/INSTALLATION.md), [user guide](docs/USER-GUIDE.md), and [troubleshooting](docs/TROUBLESHOOTING.md).
- **Bug reports and feature feedback:** open an issue on [m-Researcher-Dev/dorj-view Issues](https://github.com/m-Researcher-Dev/dorj-view/issues).
- **Security vulnerabilities:** do **not** open a public issue with exploit details. Follow [SECURITY.md](SECURITY.md) instead.

> DORJ Desktop 1.1.0 is published on the [DORJ 1.1.0 GitHub Release](https://github.com/m-Researcher-Dev/dorj-view/releases/tag/v1.1.0). Official downloads are attached to that release; verify SHA-256 against `SHA256SUMS.txt` before running any package. Online mode requires a compatible self-configured HTTPS backend; no public production backend is provided. Do not download packages from unofficial sources.

## Before opening an issue

1. Confirm you used the official [GitHub Releases page](https://github.com/m-Researcher-Dev/dorj-view/releases) and verified the SHA-256 digest against `SHA256SUMS.txt`.
2. Search existing issues to avoid duplicates.
3. Include:
   - DORJ version (`1.1.0`), package type (`setup.exe` or `portable.zip`), and architecture (`x64` or `x86`);
   - Windows version and build (run `winver`, e.g. Windows 10 22H2 build 19045) and architecture;
   - whether you used **Local/Offline (F7)** or **Online** mode;
   - whether you launched from the Start Menu/Explorer and approved the **UAC** prompt (or received Win32 error `740`);
   - for Online issues, confirm you configured your own compatible backend URL (never paste secrets or tokens);
   - exact error message or Win32 error code (`740`, `verification_required`, `inconclusive`, etc.);
   - steps to reproduce and expected vs. actual behavior.
4. Attach relevant lines from `%LOCALAPPDATA%\DORJ\logs\dorj.log` **after removing local usernames, personal paths, tokens, private server addresses, and other secrets**.

## Out of scope

- Access to private DORJ application/backend source code.
- Requests to host or provide a public production backend or to bypass quota/payment controls.
- Support for unofficial or modified builds.
- Payment/billing account issues on third-party or development backends; the Local/Offline workflow requires no account or payment.
