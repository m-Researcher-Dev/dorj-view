# Contributing

Thank you for helping improve the public DORJ Desktop distribution documentation.

This repository is the **binary distribution and user-documentation repository** for DORJ Desktop. It does **not** contain DORJ application or backend source code, and release binaries are published only as GitHub Release assets.

## Guidelines

- Read the [README](README.md), [security policy](SECURITY.md), and [system requirements](docs/SYSTEM-REQUIREMENTS.md) before proposing changes.
- Keep changes focused on documentation, screenshots, issue templates, and distribution metadata.
- For substantial changes, open an issue first so scope and accuracy can be discussed.
- Do **not** commit executables, installers, archives, databases, `.env` files, secrets, API keys, private certificates, or local configuration. Release packages belong in GitHub Releases, never in Git history.
- Do not overwrite or rename release assets, checksums, or version metadata without maintaining consistency across the README, release notes, and `SHA256SUMS.txt`.
- Do not claim features, platform support, signing status, production availability, or Online backend availability that is not verified.
- Run `git diff --check`, review the full diff, and verify Markdown links before opening a pull request.
- Use a descriptive branch name such as `docs/fix-installation-typo` or `docs/update-screenshots`.
- Update the [changelog](CHANGELOG.md) and relevant docs when a user-visible documentation change warrants it.
- Include screenshots for visual documentation changes. Only use images captured from verified builds and remove personal/test-account information where appropriate.

## Reporting issues

- For bugs, use the structured issue form on [GitHub Issues](https://github.com/m-Researcher-Dev/dorj-view/issues).
- For security issues, follow [SECURITY.md](SECURITY.md) and never disclose exploit details publicly.

The maintainer makes final decisions about scope, compatibility, release timing, and publication.
