# Release Information

Each tracked app has a detail view that shows what its developer has published, what is installed on your device, and what the release changes. This page explains what each part means.

![The app detail view showing the latest release, the installed version, and the start of the release notes](images/app-detail-release.png)
*Figure: the detail view for an app, with the latest release, the installed version, and the release notes.*

## The detail view

- **Latest release.** The version number, the name of the file Updainium selected for your system, and the release date.
- **Installed version.** The version Updainium believes is installed. The label beside it says whether it was **Detected on this device** or set by you. Use **Set installed version** to enter it manually, for example `1.2.3`.
- **Release notes.** The changelog the developer wrote for the release.
- **Hash certificate (SHA-256).** The checksum published by the source and, after a download, the checksum of the file you downloaded. See [Downloads and Verification](Downloads-and-Verification).
- **Requested file type and architecture.** The file type and architecture Updainium is set to follow for this app.
- **Source.** The repository URL.
- **Actions.** Download or update the app, edit it, check the release again, remove it from your library, or uninstall it.

## How new releases are detected

Updainium asks the app's source, such as GitHub or GitLab, for its latest release each time it checks. A check runs when Updainium opens, and whenever you select **Check for updates** or **Check release again**.

Version numbers are compared by their numeric parts, so most version formats work. For apps set to the **Stable** update channel, Updainium does not report pre-release versions, such as versions containing `alpha`, `beta`, `rc`, or a hyphen. You can change this in the app's settings (see [Managing Applications](Managing-Applications)).

## Release notes

Release notes are rendered from the developer's Markdown, so headings, lists, and links appear formatted. The notes are sanitized before they are displayed. Scroll the notes panel to read a long changelog.

## Translating release notes

If the release notes are in a language other than yours, you can translate them with the translate icon in the notes header. The translation runs on your device, not on a server.

- The first time you translate into a language, Updainium downloads the translation model for it. Later translations reuse the stored model.
- Click the same icon again to show the original text. Click it once more to show the translation again.
- Translations are kept for each app and version, so they are not mixed up between apps.
- If your language is English, there is nothing to translate, and Updainium tells you so.

Translation is machine-generated and may not be perfect. Check the original release notes if the exact wording matters.

![The release notes panel with the original English text](images/release-notes-en.png)
*Figure: release notes in their original English, with the translate icon in the header.*

![The release notes panel after translation into Spanish](images/release-notes-es.png)
*Figure: the same release notes after local translation into Spanish. The body text is translated; the release title stays in English.*

## Versions and what counts as an update

An app shows **Update** when the latest release is newer than the installed version. If the installed version is unknown, Updainium cannot say whether an update is needed. Set the installed version manually if you want to compare against a version you know is installed.

When you have set an app to skip a version or to ignore updates, Updainium does not report that release as an update. See [Managing Applications](Managing-Applications).

Next, see [Downloads and Verification](Downloads-and-Verification) to download and open the installer for the release.
