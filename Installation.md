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

Which distributions Updainium detects automatically, which ones are built and verified in CI, and which desktop-environment features to expect:

| Level | What it covers |
| :--- | :--- |
| **Built and verified in CI** | Ubuntu 22.04 (`.deb` / `.AppImage` builds, x64 plus ARM64 cross-build) and the Flatpak bundle on the `org.gnome.Platform//51` runtime. |
| **Package format auto-detection** | By `ID`/`ID_LIKE` in `/etc/os-release` (`/run/host/os-release` inside Flatpak): **Debian family** (Debian, Ubuntu, Mint, Pop!_OS, elementary, Zorin, Deepin, Kali, MX, antiX, Voyager, Pardus, Trisquel) → `.deb`; **RPM family** (Fedora, RHEL, CentOS, Rocky, AlmaLinux, SUSE/openSUSE, Mageia, Mandriva, Amazon Linux, Azure Linux, Nobara, Ultramarine) → `.rpm`. |
| **Everything else** | Arch-based and other distributions fall back to the portable `.AppImage` (or a preferred extension you set per app). |

There is **no per-desktop-environment test matrix yet**: no DE (GNOME, KDE Plasma, Xfce, …) is specifically certified. Updainium is DE-agnostic by design — it opens files through `xdg-open`/`gio`/`kde-open` or the desktop portals, stores the GitHub token in the system **Secret Service** (e.g. GNOME Keyring or KWallet), and needs a `StatusNotifierWatcher` host for the tray icon. The Flatpak manifest requests both Wayland and X11-fallback sockets, but DE-specific behavior (tray, autostart, notifications) is still being tested per environment — please report what you observe.

**PackageKit is optional.** It is a Linux-only D-Bus service (`org.freedesktop.PackageKit`) that Updainium uses only for native package operations: the **Settings → Native packages** actions (resolve, installed version, install `.deb`/`.rpm` files, remove, update) and, inside the Flatpak sandbox — where `dpkg`/`rpm`/`pkexec` are unreachable — for host-side identification and installation. App tracking, downloading, and checksum verification work fully without it. If PackageKit is missing, or the system backend (APT, DNF, …) does not advertise a given role, that action is reported as unavailable or "not supported by this backend" and you simply use your system package manager or installer instead — Updainium then opens the downloaded package with the system installer as usual. Every PackageKit transaction is interactive: the host's polkit agent asks for authorization first, so nothing is ever installed silently.

Full definitions are on the [Linux](Linux) page.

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

## Updating Updainium itself

Self-updates are manual: download the new installer from the [releases page](https://github.com/livrasand/Updainium/releases), verify it against `SHA256SUMS`, **close Updainium first**, and then run the installer so its files can be replaced. For Flatpak installs, update the bundle with `flatpak update` (or reinstall the new `.flatpak` bundle) instead.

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
