# Security

Updainium takes security seriously, especially its focus on privacy. Responsible vulnerability reports are welcome. This page summarizes the project's security policy. The full text is in [SECURITY.md](https://github.com/livrasand/Updainium/blob/master/SECURITY.md). For how the app handles data and credentials, see the [Security Model](Security-Model).

## Reporting a vulnerability

Report security issues through a GitHub security advisory:

**[Open a security advisory](https://github.com/livrasand/Updainium/security/advisories/new)**

Do not report vulnerabilities in public issues. The policy asks reporters to avoid:

- Creating public issues for unconfirmed vulnerabilities.
- Discussing exploit details in public.
- Using issues for general security questions.

### What to include

- A clear description of the vulnerability.
- Steps to reproduce it.
- The potential impact.
- The affected versions, if you know them.
- Suggested mitigations, if you have them (optional).

SECURITY.md does not publish a table of supported versions. Name the version you tested in your report.

## Response targets

These are the policy's targets. They are not guarantees.

- Acknowledgment of your report within 7 business days.
- Status updates every 7 to 14 days.
- Resolution of critical vulnerabilities within 30 days.

## Policies

- No legal action will be taken against good-faith reports.
- Anonymous reporters can receive credit if they ask for it.
- The project follows [responsible disclosure](https://en.wikipedia.org/wiki/Responsible_disclosure).
- The preferred language for communication is Spanish.

## Gist backups are public

GitHub Gists used for backups are public by design. Anyone with the Gist URL can read the backup contents without signing in. Gists are not indexed by search engines.

- Keep Gist URLs private. GitHub generates long, random URLs.
- Treat backup Gists as publicly readable. Do not store highly sensitive secrets in them.
- For a private backup, export your settings to a local file instead of using a Gist.

## Credentials

GitHub tokens are stored in the operating system's credential store (macOS Keychain, Windows Credential Manager, or Linux Secret Service). They are not stored in `localStorage` or in backup files. Disconnecting an account removes its credential from your computer.

## Third-party software

Updainium helps you find, track, and download release assets that other developers publish. It does not create, own, or independently verify that software. Downloading from the original source does not guarantee that a file is safe. You are responsible for deciding what to download and run. See [LEGAL.md](https://github.com/livrasand/Updainium/blob/master/LEGAL.md) for the full disclaimer.

Updainium is licensed under GPL-3.0-only. See the repository's LICENSE file for the full terms.
