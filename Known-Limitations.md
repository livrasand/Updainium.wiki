# Known Limitations

This page lists the limits that the project documents today. It is not a full list of bugs. Check the [Troubleshooting](Troubleshooting) page for fixes to common problems.

## Scope

- **Not a package manager.** Updainium does not replace apt, dnf, pacman, winget, or Homebrew. It tracks standalone release assets only.
- **Not for every kind of software.** It is not intended for OS packages, drivers, Android APKs, or fully unattended updates.
- **Supported sources are limited.** Built-in providers cover GitHub, GitLab, and Gitea or Forgejo (including Codeberg). Other forges need a local plugin.
- **Public releases only.** Public release pages are the supported workflow. Access to private repositories is not a documented feature.
- **Scraped sources can break.** For some sources that have no standard API, Updainium reads data from web pages. Tracking can stop working when the site changes its design, and more reliable methods may be unavailable for those sources.
- **Release checks are triggered manually or at launch.** The documented triggers are opening the app and pressing **Check for updates**. No scheduled background check is documented.

## Installation and updates

- **No silent or unattended installs.** Updainium opens the installer. You finish the installation yourself.
- **Installer formats.** Automatic selection covers `.msi`, `.exe`, `.dmg`, `.pkg`, `.AppImage`, `.deb`, and `.rpm`, plus some extensionless executables. Other formats, such as `.zip`, are used only when you set a preferred extension for the app.
- **AppImage replacement.** Updainium downloads the new AppImage and opens it. It does not replace the old file.
- **Quit timeout.** If a tracked app does not quit within 15 seconds, the update stops and you must close the app yourself.
- **Updainium updates itself manually.** Close Updainium before you run its installer.
- **Installed-version detection is partial.** Updainium detects installed versions from macOS app bundles, Windows uninstall entries, and Linux package metadata. For other apps, you can set the installed version by hand.
- **Uninstall support is partial.** Uninstalling works only for identified macOS apps, Windows uninstall entries, and Linux `.deb` or `.rpm` packages, and only after you confirm.

## Verification and trust

- **Checksums are optional for sources.** Updainium verifies a download only when the source publishes a SHA-256 value that it can read. When no checksum is published, nothing is verified.
- **No safety guarantee.** Updainium does not create, own, or independently verify the software it downloads. Downloading from the original source does not guarantee that the software is safe. You are responsible for evaluating what you run. See [LEGAL.md](https://github.com/livrasand/Updainium/blob/master/LEGAL.md).
- **Trusted code runs without a sandbox.** Themes, `init.js`, and plugins run inside the app's web view with the same access as the application UI. They are not sandboxed. Install only code you have reviewed.

## Linux specifics

- **Flatpak is beta.** The bundle is built and linted in CI on the `org.gnome.Platform//51` runtime, but a clean-system install, the PackageKit authorization flow, autostart through the Background portal, and the tray inside the sandbox have not yet been verified in detail. See [Linux](Linux).
- **Distribution auto-detection is a short list.** Native `.deb`/`.rpm` preference is recognized only for the Debian- and RPM-family IDs documented on the [Linux](Linux) page. Other distributions (for example Arch-based ones) fall back to the `.AppImage` or a manually set preferred extension. Recognition is not the same as having been tested on that distribution; only the Ubuntu 22.04 build environments run in CI.
- **No desktop-environment test matrix.** No environment (GNOME, KDE Plasma, Xfce, tiling Wayland compositors, …) is certified yet. Tray, autostart, notifications, and portal behavior are best-effort per environment.
- **PackageKit is optional.** The Settings → Native packages actions (resolve, installed version, install, update, remove) need the `org.freedesktop.PackageKit` D-Bus service and a backend that advertises the matching role. Without it, tracking and downloading are unaffected, packages open in your system installer, and you use your own package manager. Inside Flatpak, PackageKit is the only host-side install path, and every transaction still asks polkit for authorization first. See [Linux](Linux).
- **A keyring is required for tokens.** Without a Secret Service provider (GNOME Keyring, KWallet, …), the GitHub token cannot be stored.

## Platform warnings

- **macOS.** The build is ad-hoc signed but not notarized, so Gatekeeper may warn on first launch. See [Troubleshooting by Platform](Troubleshooting-by-Platform).
- **Windows.** The installers are not Authenticode-signed, so SmartScreen may warn for a new or low-reputation publisher.
- **Linux.** WebKitGTK's DMABUF renderer is disabled by default to avoid rendering artifacts.

## Backups and privacy

- **Gist backups are public by design.** Anyone with the Gist URL can read the backup. Do not store secrets in a backup Gist. For a private backup, export a JSON file locally. See [Security](Security).
- **Size limits.** A backup file can be at most 5 MB and can contain at most 1000 apps.
- **Gist backups need a token.** Creating or restoring Gist backups requires a GitHub token with Gist access.

## Accessibility

- **Conformance is an aim.** The project aims for WCAG 2.2 Level AA. This is not a verified conformance claim.
- **Evaluation is incomplete.** A systematic evaluation across operating systems, assistive technologies, input methods, and versions is not documented. Keyboard navigation, screen-reader announcements, contrast and scaling, recovery from long-running operations, and cross-platform behavior still need further evaluation.
