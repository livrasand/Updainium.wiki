# Troubleshooting

This page lists common problems and their documented fixes. For platform-specific issues, see [Troubleshooting by Platform](Troubleshooting-by-Platform). For short answers to common questions, see the [FAQ](FAQ).

## Adding a source

### The source is not recognized or the URL is rejected

Updainium checks the URL before it adds an app. It rejects a URL when:

- It is not a valid URL, or it does not use HTTPS.
- It contains a username or password.
- It does not point to a repository. The path needs at least two segments, such as `owner/repo`.
- The same repository is already in your catalog. Updainium compares URLs without regard to case or surrounding spaces.
- The preferred extension is not valid. An extension is a dot followed by letters or numbers, such as `.exe` or `.AppImage`. A missing leading dot is added for you.

**Fix:** Paste the repository address in the form `https://host/owner/repo`. Remove any login details from the URL. If the same project is already tracked, edit that entry instead of adding it again.

If the source is on a forge that Updainium does not support, add a local plugin that provides the forge. Built-in providers cover GitHub, GitLab, and Gitea or Forgejo (including Codeberg). Plugin providers are tried first, so a plugin can replace a built-in provider. See [Plugins](Plugins) and [Plugin Development](Plugin-Development).

## GitHub requests

### Release checks fail or are blocked because of rate limits

GitHub limits how many API requests an address can make. A GitHub token raises those limits. Public release pages are the supported workflow. Private repositories are not a documented feature.

**Fix:** Open **Settings** and add a GitHub token. Settings shows whether a token is saved and whether it is valid. Tokens are stored in your operating system's credential store.

## Downloads and installers

### No matching asset is found

Updainium chooses an asset in this order:

1. If you set a preferred extension for the app, it uses only assets with that extension, and it still respects the architecture when the file name names one.
2. Otherwise, it looks for native installers for your OS: `.msi`, `.exe`, `.dmg`, `.pkg`, `.AppImage`, `.deb`, and `.rpm`. If none match, it falls back to executables without an extension that carry an OS marker in the file name, and it skips files that name a different OS or architecture.

**Fix:** In the app's source settings, set the **preferred extension** to a type the release publishes, such as `.zip` or `.pkg`. Set the **architecture** to `auto`, `x86_64`, `aarch64`, `x86`, or `arm` to match the file. If the release publishes no asset for your OS and architecture, Updainium cannot choose one.

### The checksum does not match

When the source publishes a SHA-256 value, Updainium compares it with the hash of the downloaded file. If the two do not match, verification fails. The hash certificate shows both values.

**Fix:** Do not open the installer. Download the release again. Compute the hash yourself with `shasum -a 256` (macOS), `sha256sum` (Linux), or `Get-FileHash` (Windows PowerShell), and compare it with the published value. If the values still differ, the file may have been corrupted or changed. Do not run it, and report the problem to the developer.

### The tracked app does not close before the update

When an app is running, Updainium asks it to quit and waits up to 15 seconds. If the app is still running after that, the update stops and asks you to close the app yourself.

**Fix:** Close the app manually, then start the update again. Updainium cannot update itself while it runs. Close Updainium before you run its installer.

## Backups

### A backup import fails

Updainium checks the whole file before it shows a preview. A backup is rejected when:

- It is larger than 5 MB.
- It is not an Updainium backup. The file must use the format `updainium-backup`, version 1.
- It has more than 1000 apps.
- Any source URL is not an HTTPS repository URL, or it contains credentials or a query string.
- Two entries share the same ID or the same URL.

**Fix:** Import the file exactly as Updainium exported it. The default name is `updainium-settings.json`. If you edited the file by hand, restore an original copy and correct the change. Choose **Merge** to keep the apps you already track, or **Replace** to discard the current catalog and use only the backup. Replace asks for confirmation first.

## GitHub Gist sign-in and backups

Gist backups use a GitHub personal access token with Gist access.

### Sign-in or the saved token is not working

**Fix:** Create a token that has Gist access and enter it in **Settings**. Settings checks whether the token is valid. To clear a bad credential, disconnect the account and connect it again. Disconnecting removes the saved credential from your computer. Shared Gist imports do not need a sign-in.

### No backup is selected, or the selected backup has disappeared

If the account has several backups, Updainium does not pick one for you. Choose the backup you want in **Settings**. If the remembered backup was deleted, Updainium does not switch to another backup silently. Select a backup again to continue.

### An upload reports a revision conflict

Updainium checks the revision you reviewed before it uploads a backup. If the Gist changed after that, the upload is refused so that newer data is not overwritten.

**Fix:** Load or refresh the backup list, review the backup again, and then retry.

### A cancelled upload may still have been saved

If GitHub already received the upload when you cancelled it, the backup may still have been saved.

**Fix:** Check the Gist's revision history before you retry the upload.

Remember that Gist backups are public by design. Anyone with the Gist URL can read them. Do not store secrets in a Gist. For a private backup, export a JSON file locally instead. See [Security](Security) and [Backups and Restore](Backups-and-Restore).

## Still stuck?

Check [Troubleshooting by Platform](Troubleshooting-by-Platform) and the [FAQ](FAQ). If the problem persists, search the existing issues on GitHub and open a new one with the bug report template. For security problems, follow the process in [Security](Security).
