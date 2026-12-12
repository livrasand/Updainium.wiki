# Linux

This page explains how Updainium works on Linux: which package formats it recognizes, how it chooses between architectures, and what to expect from desktop integration.

Updainium is for apps that are not in your distribution's repositories. It does not replace `apt`, `dnf`, `pacman`, or other package managers.

## Supported formats

Updainium looks for these Linux formats in a release's assets:

| Format | Type | Notes |
| --- | --- | --- |
| `.AppImage` | Self-contained application image | Matching is case-insensitive |
| `.deb` | Debian and Ubuntu package | Uninstall is available |
| `.rpm` | Fedora, openSUSE, and other RPM-based package | Uninstall is available |

If an app publishes several formats, set a preferred extension for that app in its settings, for example `.AppImage`, `.deb`, or `.rpm`.

Automatic selection looks for a native format first. If none is found, it can fall back to an executable whose file name names Linux, for example `tool-linux-x86_64`.

## Architecture on Linux

Updainium labels the two common 64-bit architectures as:

- **x86_64 / AMD64 (Intel 64-bit)**: names such as `amd64`, `x64`, and `x86_64` all match.
- **aarch64 / ARM64**: names such as `arm64`, `aarch64`, and `armv8` all match.

Each app has an architecture setting. Leave it on **auto** unless the automatic choice is wrong. Assets that name a different architecture or a different operating system are never selected automatically.

> **Flatpak is how you install Updainium itself**, not a format it picks for tracked apps. Tracked apps are still downloaded as `.deb`, `.rpm`, or `.AppImage` assets. See [Flatpak (beta)](#flatpak-beta) below.

## Distributions: built, detected, and fallback

There are three different things "supported" can mean on Linux, and they are not the same:

| Level | Meaning |
| :--- | :--- |
| **Built and verified in CI** | The release workflow builds the `.deb` and `.AppImage` on **Ubuntu 22.04** (x64, plus an ARM64 cross-build from Ubuntu 24.04 ARM) and builds the Flatpak bundle in a GNOME container on the `org.gnome.Platform//51` runtime. No other distribution is run in CI. |
| **Package format auto-detection** | Updainium reads `ID` and `ID_LIKE` from `/etc/os-release` (`/run/host/os-release` inside Flatpak) and maps known families to a preferred package format. |
| **Fallback** | Anything else uses the portable `.AppImage`, or a preferred extension you set per app. |

The auto-detection recognizes these families (matching is by `ID`/`ID_LIKE` substring, so derivatives that declare a known family in `ID_LIKE` count too):

- **Debian family → `.deb`:** Debian, Ubuntu, Linux Mint, Pop!_OS, elementary OS, Zorin OS, Deepin, Kali Linux, MX Linux, antiX, Voyager, Pardus, Trisquel.
- **RPM family → `.rpm`:** Fedora, RHEL, Red Hat, CentOS, Rocky Linux, AlmaLinux, SUSE/openSUSE, Mageia, Mandriva, Amazon Linux, Azure Linux, Nobara, Ultramarine.

Arch-based distributions (Arch, Manjaro, EndeavourOS, …) are **not** in either list: there is no native package auto-selection for them, so use the `.AppImage` build, or set a preferred extension for an app that publishes something else. Recognition only decides which asset is preferred; it is not a promise that every listed distribution has been tested end-to-end. If your distribution is listed but an update behaves unexpectedly, please report it with your `ID`/`ID_LIKE` values.

## Desktop environments

There is **no published per-desktop-environment compatibility matrix**, and no specific environment (GNOME, KDE Plasma, Xfce, LXQt, Cinnamon, Budgie, a tiling Wayland compositor, …) is certified or systematically tested yet. Updainium is designed to be environment-agnostic:

- Files open through `xdg-open`, `gio open`, or `kde-open` (tried in that order), or through the desktop portals inside Flatpak.
- The GitHub token is stored through the **Secret Service** (see [Secret storage](#secret-storage)); without a provider such as GNOME Keyring or KWallet, token storage is unavailable.
- The tray icon needs a `StatusNotifierWatcher` host (requested from the sandbox as both the KDE and the freedesktop names). On environments without one, the app window still works; background/tray behavior may not.
- The Flatpak manifest requests a Wayland socket with an X11 fallback (`--socket=wayland`, `--socket=fallback-x11`), so both display servers are expected to work, but neither is documented as tested per environment.

Treat environment-specific behavior — tray visibility, start-on-login, notifications, portal file dialogs — as best-effort until a tested matrix exists, and report problems with your environment and display server named.

## PackageKit (optional)

PackageKit is a Linux-only, D-Bus-based package-management service (`org.freedesktop.PackageKit` on the system bus). Updainium uses it **optionally**; it is **not required** to track apps, check for releases, download installers, or verify checksums.

Settings → **Native packages** queries the service and shows what the local backend actually offers, then enables only those actions:

- resolve a package name and read its installed version;
- install downloaded `.deb`/`.rpm` files (`InstallFiles`);
- remove packages and update packages — only when the backend advertises those roles.

Each role is checked against the backend (for example APT on Debian-family systems, DNF on Fedora-family systems). If PackageKit is not installed, or the backend does not support a role, the corresponding action is disabled or reported as "not supported by this backend", and the UI tells you to use your system package manager instead. Downloaded packages then simply open with your system installer, as they do when PackageKit is absent.

Inside the **Flatpak** sandbox, `dpkg`, `rpm`, and `pkexec` are unreachable from the sandbox, so installed-app identification, version detection, updates, and installation go through PackageKit on the host instead. The manifest therefore requests `--system-talk-name=org.freedesktop.PackageKit`. Transactions are marked interactive, so your desktop's polkit agent asks for authorization before anything runs on the host; Updainium never installs, updates, or removes a package without that prompt.

## Flatpak (beta)

Updainium itself ships as a Flatpak bundle (`Updainium_x.x.x_x86_64.flatpak` / `Updainium_x.x.x_aarch64.flatpak`), built on the `org.gnome.Platform//51` runtime; install it with `flatpak install --user <file>.flatpak` (requires the Flathub remote for the runtime). Files are accessed through portals and the manifest grants no direct filesystem access.

**Status: beta.** The CI workflow builds the bundle and lints the manifest and AppStream metadata on each release, but the following have **not yet been verified in detail**: a clean-system install, the PackageKit authorization flow described above, autostart through the Background portal, and the tray icon inside the sandbox. Prefer the `.deb`, `.rpm`, or `.AppImage` build if you need the most-tested path today, and please report Flatpak-specific problems with your distribution and desktop environment named.

## What happens when you update

1. Updainium checks the release page of the app you track.
2. It detects the installed version from the package metadata for `.deb` and `.rpm` installs. You can also set the installed version by hand to preview an update.
3. You review the release notes and approve the download.
4. If the tracked app is running, Updainium asks it to close before the download. If the app does not exit, you are asked to close it yourself.
5. The file downloads over HTTPS with progress shown. If the source publishes a SHA-256 checksum, Updainium checks the file against it. If the checksum does not match, Updainium does not open the file.
6. Updainium hands the file to your desktop's default handler.

### AppImage files

Updainium downloads the new AppImage and opens it. It does not remove or replace the old file. Keep, move, or delete the old AppImage yourself.

### Packages

For `.deb` and `.rpm` files, Updainium opens the package with the default handler. Updainium can also uninstall `.deb` and `.rpm` packages it identifies, but only after you confirm. Inside Flatpak, uninstall and install go through the optional [PackageKit](#packagekit-optional) integration instead; without it, the package opens in your system installer as usual.

## Desktop integration

- **Start on login** and **keep running in the background** are optional and off by default.
- Updainium registers the `updainium://` link scheme. Links such as `updainium://add?url=...` can open the app and add a source. See [Deep Links](Deep-Links).
- Settings are stored in `~/.config/com.livrasand.updainium`. Plugins go in the `plugins` folder inside that directory.

## Secret storage

Updainium stores a GitHub token in the **Secret Service**, the keyring standard used on Linux. Linux needs an available Secret Service provider, such as **GNOME Keyring** or **KWallet**. Without one, the token cannot be stored. Tokens are never written to the settings file or to backup files.

## Rendering

Updainium turns off WebKitGTK's DMABUF renderer at startup to avoid rendering artifacts on some systems. It does this only if the environment variable `WEBKIT_DISABLE_DMABUF_RENDERER` is not already set.

## Verifying a download

Download `SHA256SUMS` from the same release and compare it with your file:

```sh
sha256sum Updainium_amd64.AppImage
```

## Troubleshooting

Problems specific to Linux, such as a missing keyring or a window that renders incorrectly, are listed in [Troubleshooting by Platform](Troubleshooting-by-Platform). For problems that apply to every system, see [Troubleshooting](Troubleshooting).

See also: [Windows](Windows), [macOS](macOS), [Architecture and Compatibility](Architecture-and-Compatibility).
