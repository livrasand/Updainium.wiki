# Windows

This page explains how Updainium works on Windows: which installer types it recognizes, how it picks one for you, and what to expect when it opens an installer.

## Supported installer types

Updainium looks for these Windows installer formats in a release's assets:

| Format | Type |
| --- | --- |
| `.msi` | Windows Installer package |
| `.exe` | Setup program (NSIS installers are common) |
| `.zip` | Archive |

When you have not set a preferred extension, automatic selection checks `.msi`, then `.exe`, then `.zip`, and picks the first match for your architecture.

## Architecture on Windows

Updainium labels the 64-bit Intel and AMD architecture **x86_64 / AMD64 (Intel 64-bit)**. Asset names that say `amd64`, `x64`, or `x86_64` are all treated as a match.

Each app has an architecture setting:

- **auto** (default): Updainium uses the architecture of your Windows system.
- **x86_64**, **aarch64**, **x86**, or **arm**: choose one if the automatic choice is wrong, for example when an app publishes several builds.

Assets that name a different architecture, or that name a different operating system, are never selected automatically.

## What happens when you update

1. Updainium checks the release page of the app you track and compares its version with the installed version.
2. Installed versions are detected from the Windows uninstall registry. You can also set the installed version by hand to preview an update.
3. You review the release notes and approve the download.
4. If the tracked app is running, Updainium asks it to close before the download. If the app does not exit, the update stops and you are asked to close it yourself.
5. The installer is downloaded over HTTPS with progress shown. If the source publishes a SHA-256 checksum, Updainium compares it with the downloaded file.
6. Updainium opens the installer with the program Windows uses for that file type. It does not run an unattended installation.

If the checksum does not match, Updainium does not open the installer.

## SmartScreen warnings

The Windows installers published with Updainium itself are not Authenticode-signed. Windows SmartScreen may therefore show a warning, especially for a new or low-reputation publisher.

Before you choose **More info → Run anyway**:

1. Download the `SHA256SUMS` file from the same release.
2. Compare the checksum with the one for your installer.

To compute a hash in PowerShell:

```powershell
Get-FileHash .\Updainium-setup.exe -Algorithm SHA256
```

Updainium does not control whether a third-party installer is signed. It only reports the checksum the source publishes.

## Where Windows stores data

| Item | Location |
| --- | --- |
| Settings and backups | `%APPDATA%\com.livrasand.updainium` |
| Plugins | `%APPDATA%\com.livrasand.updainium\plugins` |
| GitHub token | Windows Credential Manager |

Tokens are never written to the settings file or to backup files.

## Updating Updainium itself

Updainium does not update itself automatically. Close Updainium before you run its new installer, so its files can be replaced.

## Troubleshooting

Problems specific to Windows, such as a stuck update or a missing installed version, are listed in [Troubleshooting by Platform](Troubleshooting-by-Platform). For problems that apply to every system, see [Troubleshooting](Troubleshooting).

See also: [macOS](macOS), [Linux](Linux), [Architecture and Compatibility](Architecture-and-Compatibility).
