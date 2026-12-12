# Installation

Updainium is distributed as installers on its [releases page](https://github.com/livrasand/Updainium/releases). Download the latest release for your platform, verify it (see [Verify your download](#verify-your-download) below), and run it like any other installer. Per-platform notes are on the [Windows](Windows), [macOS](macOS), and [Linux](Linux) pages.

## Windows

- `Updainium_x.x.x_x64-setup.exe`: setup installer (x64).
- `Updainium_x.x.x_x64_en-US.msi`: MSI installer (x64).
- `Updainium_x.x.x_x64_portable.zip`: portable build (x64).
- `Updainium_x.x.x_arm64_en-US.msi`: MSI installer (ARM64).
- `Updainium_x.x.x_arm64_portable.zip`: portable build (ARM64).

The Windows installers are not Authenticode-signed, so SmartScreen may warn about a new or low-reputation publisher on first run. See [Windows](Windows) for installation notes.

## macOS

- `Updainium_x.x.x_aarch64.dmg`: disk image for Apple Silicon.
- `Updainium_x.x.x_x64.dmg`: disk image for Intel Macs.
- `Updainium_x.x.x_universal.dmg`: universal binary for both architectures.

The macOS build is not notarized, so Gatekeeper may block it on first launch. Open **System Settings → Privacy & Security** and choose **Open Anyway**. See [macOS](macOS) for details.

## Linux

Pick the build that matches your distribution family and architecture:

- `Updainium_x.x.x_amd64.AppImage`: portable AppImage (x64). Runs on almost any distribution; desktop integration (menu entry, file associations) is up to you.
- `Updainium_x.x.x_amd64.deb`: package for the Debian family (Debian, Ubuntu, Mint, Pop!_OS, and derivatives) on x64.
- `Updainium_x.x.x_arm64.deb`: Debian-family package for ARM64.
- `Updainium-x.x.x-1.x86_64.rpm`: package for the RPM family (Fedora, RHEL/Rocky/AlmaLinux, openSUSE/SUSE, and derivatives) on x64.
- `Updainium-x.x.x-1.aarch64.rpm`: RPM-family package for ARM64.

Which distributions Updainium detects automatically, which ones are built and verified in CI, and which desktop-environment features to expect are defined on the [Linux](Linux) page.

### Flatpak (beta)

- `Updainium_x.x.x_x86_64.flatpak` and `Updainium_x.x.x_aarch64.flatpak`: Flatpak bundles, built on the `org.gnome.Platform//51` runtime.

The Flatpak build is in **beta** and has not yet been verified in detail on real systems (clean-system install, the PackageKit authorization flow, autostart, and the tray inside the sandbox). Install it from a downloaded bundle with:

```sh
flatpak install --user Updainium_x.x.x_x86_64.flatpak
```

This requires Flatpak installed with the Flathub remote enabled (`flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo`), from which the GNOME runtime is fetched.

See [Linux](Linux) for installation notes, including the optional role of PackageKit.

## Verify your download

Each release includes a `SHA256SUMS` file. Download it from the same release and compare the SHA-256 hash of your installer with the value listed for it. You can use `sha256sum` on Linux, `shasum -a 256` on macOS, or `Get-FileHash` in PowerShell on Windows. Verifying the file before you run it is recommended, especially on Windows, where the installers are not Authenticode-signed.

## First run

When Updainium opens, it checks your tracked apps for new releases. You can also press **Check for updates** at any time. Two options are off by default: start on login and keep running in the background (tray mode).

## Building from source

Developers can build Updainium from source. The project requires Node.js 22, npm, and a stable Rust toolchain. From the repository root:

```bash
npm ci
npm run tauri dev     # run the app in development mode
npm run tauri build   # produce installers for your platform
```

The full contributor workflow, including checks to run before a pull request, is in [CONTRIBUTING.md](https://github.com/livrasand/Updainium/blob/master/CONTRIBUTING.md).

## Next steps

Once Updainium is running, follow [First Steps](First-Steps) to add your first app.
