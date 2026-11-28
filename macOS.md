# macOS

This page explains how Updainium works on macOS: which installer types it recognizes, how it chooses between Apple Silicon and Intel builds, and what to expect when you open a downloaded installer.

## Supported installer types

Updainium looks for these macOS formats in a release's assets:

| Format | Type |
| --- | --- |
| `.dmg` | Disk image, the usual choice for macOS apps |
| `.pkg` | Installer package |

Use **Settings** for an app to set a preferred extension, such as `.dmg`, if an app publishes several formats.

## Apple Silicon and Intel

Updainium labels the two macOS architectures as:

- **aarch64 / ARM64 (Apple Silicon)**: Macs with M-series chips.
- **x86_64 / AMD64 (Intel 64-bit)**: Intel-based Macs.

Asset names that say `arm64`, `aarch64`, or `armv8` match Apple Silicon. Names that say `x86_64`, `amd64`, or `x64` match Intel.

Each app has an architecture setting:

- **auto** (default): Updainium uses the architecture of your Mac.
- A specific value: choose one when the automatic choice is wrong, for example when you want the Intel build on an Apple Silicon Mac.

Assets that name a different architecture or a different operating system are never selected automatically.

## What happens when you update

1. Updainium checks the release page of the app you track.
2. It detects the installed version from the app's macOS app bundle. You can also set the installed version by hand to preview an update.
3. You review the release notes and approve the download.
4. If the tracked app is running, Updainium asks it to quit before the download. If the app does not quit, the update stops and you are asked to close it yourself.
5. The file downloads over HTTPS with progress shown. If the source publishes a SHA-256 checksum, Updainium checks the downloaded file against it.
6. Updainium opens the `.dmg` or `.pkg` with the default macOS handler. It does not install anything without your action.

If the checksum does not match, Updainium does not open the file.

## Gatekeeper and the first launch

The macOS build of Updainium is ad-hoc signed but **not notarized**. macOS may therefore show a warning the first time you open it.

To allow it:

1. Open **System Settings → Privacy & Security**.
2. Find the message about Updainium and choose **Open Anyway**.

You can also build Updainium from source.

This note covers Updainium itself. Updainium does not sign or notarize the apps you track.

## Where macOS stores data

| Item | Location |
| --- | --- |
| Settings and backups | `~/Library/Application Support/com.livrasand.updainium` |
| Plugins | `~/Library/Application Support/com.livrasand.updainium/plugins` |
| GitHub token | macOS Keychain |

Tokens are never written to the settings file or to backup files.

## Uninstalling apps

For apps Updainium identifies as macOS apps, you can remove them from Updainium. Removal always asks for confirmation first.

## Verifying a download

Download `SHA256SUMS` from the same release and compare it with your file:

```sh
shasum -a 256 Updainium.dmg
```

## Troubleshooting

Problems specific to macOS, such as the Gatekeeper warning or a missing installed version, are listed in [Troubleshooting by Platform](Troubleshooting-by-Platform). For problems that apply to every system, see [Troubleshooting](Troubleshooting).

See also: [Windows](Windows), [Linux](Linux), [Architecture and Compatibility](Architecture-and-Compatibility).
