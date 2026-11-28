# Troubleshooting by Platform

This page lists common problems for each operating system, with the cause and the fix. For problems that are not tied to a platform, see [Troubleshooting](Troubleshooting).

## All platforms

| Symptom | Cause | Fix |
| --- | --- | --- |
| The update stops with a message to close the app | The tracked app is running and did not exit within about 15 seconds | Close the app yourself, then check for updates again |
| Updainium did not open the installer | The downloaded file does not match the SHA-256 checksum published by the source | Do not run the file. Check that you selected the right asset, then try again. If the mismatch persists, report it to the app's developer |
| "This app has no downloadable release asset" | No asset matched the app's architecture or preferred extension | Set the architecture or preferred extension for that app in its settings |
| The source is rejected | The URL is not HTTPS, contains a username or password, or lacks an owner and repository name | Use the full HTTPS repository URL. See [Supported Providers](Supported-Providers) |
| Updainium does not update itself | Self-updates are manual by design | Close Updainium before running its new installer |
| A `updainium://` link does nothing | The link has an unsupported route or a payload over 2 MiB | Use a supported form such as `updainium://add?url=...`. See [Deep Links](Deep-Links) |

Links that arrive while the app is starting are kept in a queue, so they are not lost.

## Windows

### SmartScreen blocks the installer

Windows SmartScreen may warn about an installer that is not Authenticode-signed, especially from a new publisher.

1. Download `SHA256SUMS` from the same release.
2. Compute the hash, for example with `Get-FileHash .\installer.exe -Algorithm SHA256`.
3. If the hash matches, choose **More info → Run anyway**.

### The installed version is not detected

Installed versions on Windows are read from the uninstall registry. If the app does not have an uninstall entry, set the installed version by hand in the app's settings.

### Updainium picks the wrong installer

Set the app's architecture to `x86_64` (64-bit Intel and AMD), or set a preferred extension such as `.msi`, so the right asset is chosen.

### Saved settings or plugins are not found

Settings and plugins are in `%APPDATA%\com.livrasand.updainium`. Plugins go in the `plugins` folder inside it.

## macOS

### Gatekeeper warning on first launch

The macOS build of Updainium is ad-hoc signed but not notarized. On first launch:

1. Open **System Settings → Privacy & Security**.
2. Choose **Open Anyway** for Updainium.

Or build Updainium from source.

### The installed version is not detected

Installed versions on macOS come from the app bundle. If an app's bundle cannot be identified, set the installed version by hand in the app's settings.

### The wrong Mac build is chosen

Set the app's architecture: **aarch64 / ARM64 (Apple Silicon)** for M-series Macs, or **x86_64 / AMD64 (Intel 64-bit)** for Intel Macs.

### Plugins or settings are not found

Settings and plugins are in `~/Library/Application Support/com.livrasand.updainium`.

## Linux

### GitHub token cannot be saved

Tokens are stored in the Secret Service. Install or start a provider such as **GNOME Keyring** or **KWallet**, then try again.

### The window renders incorrectly

Updainium turns off WebKitGTK's DMABUF renderer at startup to avoid rendering artifacts. If you have set `WEBKIT_DISABLE_DMABUF_RENDERER` yourself, Updainium keeps your value.

### The installed version of an AppImage is not detected

Installed versions are detected from macOS app bundles, Windows uninstall entries, and Linux `.deb` and `.rpm` package metadata. An AppImage is not covered, so set its installed version by hand.

### The old AppImage is still there after an update

Updainium downloads the new AppImage and opens it, but it does not replace the old file. Remove or move the old file yourself.

### Uninstall is not offered for an app

Uninstall is available only for `.deb` and `.rpm` packages that Updainium identifies. Its uninstall support does not cover AppImage files.

## Still stuck?

- Check the [Known Limitations](Known-Limitations) page.
- See [Troubleshooting](Troubleshooting) for general help.
- For security issues, follow [Security](Security) rather than opening a public issue.
