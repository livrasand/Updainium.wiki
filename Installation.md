# Installation

Updainium is distributed as installers on its [releases page](https://github.com/livrasand/Updainium/releases). Download the latest release for your platform and run it like any other installer. Per-platform notes are on the [Windows](Windows), [macOS](macOS), and [Linux](Linux) pages.

## Windows

- `Updainium-x.x.x_x64-setup.exe`: setup installer (x64).
- `Updainium-x.x.x_x64_en-US.msi`: MSI installer (x64).

See [Windows](Windows) for installation notes.

## macOS

- `Updainium_x.x.x_aarch64.dmg`: disk image for Apple Silicon.

The macOS build is not notarized, so Gatekeeper may block it on first launch. See [macOS](macOS) for how to open it.

## Linux

- `Updainium_x.x.x_amd64.AppImage`: portable AppImage.
- `Updainium_x.x.x_amd64.deb`: package for Debian-based systems.
- `Updainium-x.x.x-1.x86_64.rpm`: package for RPM-based systems.

See [Linux](Linux) for installation notes.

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
