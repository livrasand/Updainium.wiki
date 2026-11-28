# Updating Your First Application

Once an app is in your library, Updainium keeps checking its release page. This page explains how an update is detected and how to install it.

## How Updainium detects an update

Updainium compares the installed version of an app with the latest release on its source page. Version comparison works on the numbers in the version string, so tags that are not strict semantic versions, such as `v2024.10.1-RELEASE`, are still compared correctly. Versions are considered equal when only trailing zeros differ, so `1.2` and `1.2.0` are treated as the same version.

Updainium learns the installed version in one of two ways:

- **Detected on this device.** Updainium reads it from macOS app bundles, Windows uninstall entries, or Linux package metadata.
- **Set manually.** Open the app and select **Set installed version**. Setting an older version lets you preview an update even when the app is already current.

When the latest release is newer than the installed version, the action button for the app changes to **Update**. Apps without a known installed version show **Install** instead.

Checks run when Updainium opens. You can start one at any time with **Check for updates** in the top bar, or with **Check release again** on an app's detail view.

## Update an app

1. Open the app from the library and read the **Latest release** card. Compare the version with the **Installed version**.
2. Read the **Release notes**. Use the translate button in the notes header if the notes are in another language. See [Release Information](Release-Information).
3. Check the **Hash certificate (SHA-256)** section. It shows whether a checksum was published for the file.
4. Click **Update**, or **Download release asset** if you only want the installer.
5. Watch the progress card. It moves through closing, downloading, verifying, and opening.
6. When the installer opens, finish the installation in the installer window.

## If the app is running

If the app is open when you start an update, Updainium asks it to close gracefully before the download begins. If the app does not close, Updainium stops and asks you to close it yourself, then try again. Updainium records that the app was running. Once it detects that the new version is installed, it reopens the app and shows a confirmation.

## Updating Updainium itself

Updainium does not update itself automatically. To update it, close Updainium first, then run the new installer. Updainium refuses to start an automated update of its own app, and shows a message asking you to close it.

## If an update fails

- If the download fails, Updainium retries it a few times before it reports an error.
- If the file fails the SHA-256 check, Updainium does not open the installer. See [Downloads and Verification](Downloads-and-Verification).

For the full download sequence, see [Downloads and Verification](Downloads-and-Verification).
