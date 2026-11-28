# Downloads and Verification

This page explains how Updainium chooses the installer for an app, how it downloads and checks the file, and what it does before it opens the installer. The key rule is that Updainium never installs or updates anything without your confirmation. It downloads a file and opens the installer only after you start the action, and you complete the installation yourself.

## How Updainium selects the file

For each release, Updainium looks at the file names the developer published and selects the installer for your system.

- **Automatic platform match.** When you have not set a file extension, Updainium looks for the native installer formats for your operating system: `.msi`, `.exe`, `.dmg`, `.pkg`, `.AppImage`, `.deb`, and `.rpm`. If none is found, it looks for a plain executable whose name identifies your operating system, and skips files built for other systems or architectures.
- **Explicit file extension.** When you set an extension for the app, Updainium selects only files with that extension, and still respects the architecture in the file name.
- **Architecture.** Updainium treats common architecture names as the same, such as `amd64`, `x86_64`, and `x64`.

The detail view shows the **Requested file type** (either **Automatic platform match** or your chosen extension), the **Architecture**, and the file that was selected. You can change either setting by editing the app; see [Adding Applications](Adding-Applications).

![The release asset list in the detail view, with the requested file type and architecture shown above the download button](images/asset-selection.png)
*Figure: the release files for an app. Updainium selects one of them based on the requested file type and architecture.*

## Download and install sequence

When you click **Download release asset**, **Install**, or **Update**, Updainium moves through four phases:

1. **Closing.** If the app is running, Updainium asks it to close gracefully. If the app does not close, the update stops and asks you to close the app yourself, then try again. Updainium itself cannot be updated this way; see [Updating Your First Application](Updating-Your-First-Application).
2. **Downloading.** The file is downloaded over HTTPS with a progress bar that shows the amount received. You can pause the download or cancel it. If a download fails, Updainium retries it a few times before it reports an error.
3. **Verifying.** Updainium checks the file's SHA-256 checksum, as described below.
4. **Opening.** Updainium opens the installer with your operating system's default handler, and you finish the installation.

![The download progress card showing a download in progress with Pause and Cancel buttons](images/download-progress.png)
*Figure: a download in progress, with the progress bar and the Pause and Cancel buttons.*

## Checksum verification

A SHA-256 checksum is a fingerprint of a file. When the developer publishes one for a release file, Updainium compares it with the fingerprint of the file you downloaded. The result is shown in the **Hash certificate (SHA-256)** section of the detail view.

```mermaid
flowchart TD
    A["Download finished"] --> B{"Checksum published by the source?"}
    B -- Yes --> C{"Downloaded file matches it?"}
    C -- Yes --> D["Status: Verified. Installer opens"]
    C -- No --> E["Status: Verification failed. File is not opened"]
    B -- No --> F["Fingerprint calculated locally. Status: No checksum available. Installer opens"]
```

The possible outcomes are:

- **Verified.** The downloaded file matches the checksum published by the source. The installer opens.
- **Verification failed.** The file does not match the published checksum. Updainium does not open the installer. Do not run the file yourself. Check the release page for a corrected asset or checksum.
- **Pending verification.** A checksum is published, but the file has not been downloaded yet.
- **No checksum available.** The source did not publish a checksum for this file. Updainium still calculates the file's SHA-256 fingerprint, but it has nothing to compare it with, so the file cannot be verified against the source. The installer still opens.

![The hash certificate section showing a matching published and downloaded checksum with a Verified status](images/sha256-verified.png)
*Figure: a verified download. The published and downloaded checksums match, and the integrity status shows Verified.*

For an installed app, the detail view also offers a **Verify checksum** button to run the check again.

If no checksum is published, Updainium cannot confirm the file against the source. If you need more assurance, compare the file with a copy from the developer's website before you install it.

## Reopening a downloaded file

Updainium keeps downloaded installers locally. When a download is ready, the latest release card shows an **Open downloaded file** link, so you can open the installer again without downloading it a second time.

## What Updainium does not do

- It does not install or update an app unless you start the action.
- It does not run an unattended installation. It opens the installer, and you complete the installation.
- It does not download over unencrypted connections. Downloads use HTTPS only.
- It does not update itself automatically. See [Updating Your First Application](Updating-Your-First-Application).
- It does not uninstall apps without a confirmation. See [Managing Applications](Managing-Applications).
