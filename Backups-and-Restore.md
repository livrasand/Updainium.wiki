# Backups and Restore

Updainium can save your tracked apps and startup preferences to a JSON file, or to a GitHub gist, and restore them later or on another computer. Both options are in **Settings**: **Import and export** handles files, and **GitHub Gist backups** handles gists.

![Import and export section of Settings](images/settings-import-export.png)
*Figure: the Import and export section of Settings.*

## What a backup contains

A backup includes:

- tracked repository URLs and app identifiers
- file and architecture preferences for each app
- startup and background settings
- your main-backup selection per GitHub account, and plugin settings

A backup does **not** include downloaded files, release caches, local file paths, or GitHub credentials. Tokens are never written to a backup file or to a gist.

Backups use a versioned JSON format, saved as `updainium-settings.json`. A backup file can be up to 5 MB and can contain up to 1,000 apps.

## Export a JSON backup

1. Open **Settings** and go to **Import and export**.
2. Click **Export JSON**.
3. In the save dialog, keep the suggested name `updainium-settings.json`, or choose another name and folder, then save.
4. A "JSON backup saved." message confirms the export. Cancelling the dialog saves nothing.

![Save dialog for exporting a JSON backup](images/settings-export-save-dialog.png)
*Figure: the save dialog for exporting JSON, with the default name `updainium-settings`.*

## Import a JSON backup

1. Click **Import JSON** and choose a `.json` backup file.
2. Updainium validates the whole file before showing a preview. A malformed file shows an error and leaves your catalog unchanged.
3. The **Review backup** panel shows the number of apps, the export date, and the first eight apps.
4. Choose an **Import behavior**:
   - **Add to current apps** (merge) keeps your existing apps and adds the ones that are missing. An incoming app whose repository URL already exists is skipped. If an incoming app's ID conflicts with a different app, it gets a new ID.
   - **Clean and import** (replace) replaces the whole app catalog with the backup. A warning appears before you confirm.
5. Optionally tick **Apply startup and background preferences**.
6. Click **Confirm import**, or **Cancel** to leave everything as it was.

If you move a backup to a computer that runs another operating system, review the file preferences afterward. App identifiers and file preferences may need adjusting.

## GitHub Gist backups

Gist backups store the same data in a GitHub gist, so you can restore it on any computer where you connect your account.

![GitHub Gist backups section of Settings](images/settings-gist-backups.png)
*Figure: the GitHub Gist backups section of Settings.*

### Connect your account

Gist backups use a GitHub personal access token:

1. Click **Create GitHub token**. GitHub opens with the `gist` scope and an Updainium description already selected. Choose an expiration and generate the token.
2. Paste the token into Settings and click **Connect token**.

A fine-grained token with Gists read and write permission also works. No OAuth app setup is needed.

The token is stored in your operating system's credential store: macOS Keychain, Windows Credential Manager, or Linux Secret Service. On Linux, a Secret Service provider such as GNOME Keyring or KWallet must be available. After a restart, Updainium loads the saved token and you do not have to connect again.

### Choose a main backup

Click **Load backups** after connecting to fetch your Updainium gists. Opening Settings reuses the list loaded earlier in the same session. Click **Refresh** to check GitHub for changes.

- If you have one backup gist, it becomes the main backup automatically.
- If you have several, choose the main backup once. Updainium remembers the choice for that GitHub account.

Existing gists are never deleted or merged automatically.

### Create or update a backup

- **Create backup**: when you have no main backup, choose **Secret** or **Public** and click this button. A secret gist is unlisted, but anyone with the link can read it. A public gist is visible to everyone and can be found on GitHub.
- **Update backup**: when a main backup exists, this becomes the primary action. The update reuses the same gist, keeps its visibility, and keeps older revisions in GitHub's history. Before uploading, Updainium checks that the gist has not changed since you reviewed it. If another device changed it in the meantime, the update stops and asks you to refresh and review again.
- **Create separate backup**: creates a new gist for a different app collection. It becomes the main backup, and the previous gist is kept.

### Restore from a gist

1. Click **Restore backup** to load the revision history.
2. Choose **Latest version** or a dated older revision, then click **Preview restore**.
3. The preview uses the same import options described above.

Restoring an older revision changes only your local data. It does not roll back the gist. **Open gist** opens the main backup in your browser.

### Import someone else's gist

Under **Import from a shared gist**, paste a gist URL or ID and click **Preview gist import**. Public and secret gists can be imported without signing in. Shared imports keep your startup preferences by default.

### Disconnect

**Disconnect** removes the saved token and the local session. It does not delete your gists or revoke the token on GitHub. If you no longer need the token, revoke it on GitHub's token settings page.

GitHub requests show a progress dialog with a **Cancel** button. If you cancel an upload, GitHub may already have received it, so check the gist before you try again.
