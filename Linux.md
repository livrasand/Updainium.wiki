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

For `.deb` and `.rpm` files, Updainium opens the package with the default handler. Updainium can also uninstall `.deb` and `.rpm` packages it identifies, but only after you confirm.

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
