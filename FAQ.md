# FAQ

## About Updainium

### What is Updainium?

Updainium is a free, open-source desktop application updater for Windows, macOS, and Linux. It follows the official release pages of the apps you track, tells you when a new version is available, picks the installer that matches your OS and architecture, verifies the published SHA-256 checksum when the source provides one, and opens the installer only after you approve it.

### Is Updainium a package manager?

No. Updainium does not replace apt, dnf, pacman, winget, or Homebrew. It is meant for apps that are not in your operating system's repositories, such as AppImages, standalone EXE or MSI files, DMGs, and other release assets that developers publish directly on their release pages.

### Which platforms and sources does it support?

Updainium runs on Windows, macOS, and Linux. It tracks releases from GitHub, GitLab, Gitea, Forgejo, and Codeberg, including self-hosted GitLab, Gitea, and Forgejo instances. Other forges can be added with a local plugin. The installer formats offered for an app depend on the assets that its developer publishes.

### Which Linux distributions and desktop environments are supported?

Builds are verified in CI on Ubuntu 22.04 (`.deb`/`.AppImage`) and as a Flatpak on the GNOME 51 runtime. At runtime, Updainium auto-detects Debian-family distributions (Debian, Ubuntu, Mint, Pop!_OS, derivatives, …) for `.deb` assets and RPM-family ones (Fedora, RHEL/Rocky/AlmaLinux, openSUSE, …) for `.rpm` assets; everything else, including Arch-based systems, uses the portable `.AppImage`. No desktop environment is certified yet — integration (file opening, keyring, tray) is environment-agnostic and best-effort per DE. The full matrix is on the [Linux](Linux) page.

### Is PackageKit required?

No. PackageKit is an optional, Linux-only service used only for the Settings → Native packages actions (and for host-side installs from inside the Flatpak sandbox). If it is missing or its backend lacks a role, tracking and downloads still work and packages open in your system installer instead. See [Linux](Linux).

### Is it free and open source?

Yes. Updainium is licensed under GPL-3.0. It does not require an account, a subscription, or a proprietary backend.

## Updates

### Does Updainium update apps automatically?

No. Updainium does not install or update anything without your confirmation. Release checks run when the app opens and when you press **Check for updates**. When you approve an update, Updainium downloads the installer and opens it. You complete the installation yourself.

### Does it support AppImage updates?

Yes. You can set `.AppImage` as the preferred extension for an app, and Updainium will select that asset on Linux when the release publishes one. It downloads the new AppImage and opens it. Replacing the old file is up to you.

### Can Updainium update itself?

Not automatically. Updating Updainium is a manual step. To keep Updainium up to date, you can add `https://github.com/livrasand/Updainium` to your catalog and track its releases. Close Updainium before you run its installer so that its files can be replaced.

### Can I use Updainium offline?

Release checks and downloads need a network connection. Your catalog, your settings, and any installers you have already downloaded stay on your computer, so you can reopen a downloaded installer without checking again.

## Privacy and data

### Does Updainium collect telemetry?

No. There is no analytics endpoint, no account system, and no proprietary backend. Network requests are limited to release checks, downloads, and the optional GitHub backup features that you turn on.

### Where are my settings and backups stored?

Settings are stored in a versioned `settings.json` file in the app configuration directory:

| System | Configuration directory |
| --- | --- |
| macOS | `~/Library/Application Support/com.livrasand.updainium` |
| Linux | `~/.config/com.livrasand.updainium` |
| Windows | `%APPDATA%\com.livrasand.updainium` |

GitHub tokens are kept in the operating system's credential store (macOS Keychain, Windows Credential Manager, or Linux Secret Service), not in settings or backup files. You create JSON backups and GitHub Gist backups from **Settings → Import and export**. See [Backups and Restore](Backups-and-Restore) for details.

## Verification and warnings

### Why might a checksum be missing?

Updainium verifies a download only when the release publishes a SHA-256 value that it can read. It reads the value from the release data (the `digest` field first, then a `sha256` field) and accepts only a 64-character hexadecimal value. If the source publishes no checksum, or publishes one in a form Updainium does not read, no hash is shown and the file is not verified. In that case, compare the file's hash with a checksum from the developer by hand, using `shasum -a 256`, `sha256sum`, or `Get-FileHash`.

### Why do macOS and Windows warn when I open an installer or the app?

The macOS build of Updainium is ad-hoc signed but not notarized, so Gatekeeper may show a warning on first launch. To allow it, open **System Settings → Privacy & Security → Open Anyway**, or build the app from source. The Windows installers are not Authenticode-signed, so SmartScreen may warn about a new or low-reputation publisher. Check the SHA-256 checksum first, then choose **More info → Run anyway**. For more platform details, see [Troubleshooting by Platform](Troubleshooting-by-Platform).

## Getting help

### How do I report a bug?

Search the existing issues first, then open a new issue with the bug report template on GitHub. The project does not accept blank issues. Issues must be written by a person, because the project's AI policy prohibits generative AI tools for project-related content. Do not report security vulnerabilities in public issues. Use the process in [Security](Security) instead.

For more problems and fixes, see [Troubleshooting](Troubleshooting).
