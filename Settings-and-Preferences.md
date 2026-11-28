# Settings and Preferences

Settings controls how Updainium runs in the background, how often it checks for updates, whether release notes are translated, and how you back up your catalog. To open it, run **Open settings** from the [Command Palette](Command-Palette).

Backups and GitHub Gist options are described in [Backups and Restore](Backups-and-Restore).

## App behavior

Two switches control how Updainium starts and stays running:

- **Keep running in the background**: when this is on, closing the window keeps Updainium available in the system tray.
- **Start when the system starts**: launches Updainium automatically when you sign in.

![App behavior section of Settings](images/settings-app-behavior.png)
*Figure: the App behavior section with the background and login switches.*

## Automatic update checks

The **Frequency** slider sets how often Updainium checks your tracked apps for new releases. The choices are **Off**, **Hourly**, **Daily**, **Weekly**, and **Monthly**. With **Off**, Updainium only checks when you ask and does not look for updates in the background.

## Release notes translation

Release notes can be translated on your device. The setting is labeled **Translate release notes locally**, and its description says no release content is sent to external services.

To turn it on:

1. Switch on **Translate release notes locally**.
2. Read the **Enable local translation?** dialog. Translation can use a noticeable amount of memory and storage. The dialog suggests at least 4 GB of RAM (8 GB recommended) and roughly 60 to 140 MB per language model.
3. Click **Download and enable** to download the model for your language and turn translation on, or **Cancel** to leave it off.

If local translation is unavailable or fails, Updainium keeps showing the original release notes.

Use **Preferred language** to choose the target language. The list covers many languages, including English, Español, Français, and Deutsch. The dropdown is disabled until translation is turned on.

**Clear translation cache** deletes saved translations. A status line reports how many were removed.

![Release notes translation section](images/settings-release-translation.png)
*Figure: the release notes translation section.*

![Enable local translation dialog](images/settings-enable-translation-dialog.png)
*Figure: the dialog that appears when you enable local translation.*

## GitHub API token

Release and update checks call the GitHub API. Behind some networks, GitHub can block unauthenticated requests. A personal access token keeps those checks reliable. The token is optional.

1. Click **Create GitHub token**. This opens GitHub's token page. Create a token **without any scopes**; a classic token with no scopes can read public repository data.
2. Paste the token into **GitHub token** and click **Save token**. Updainium checks the token with GitHub before saving it.
3. To delete the token later, click **Remove token**.

This token is separate from the GitHub sign-in used for gist backups. Gist backups need a token with the `gist` scope, but the API token does not. The API token is stored in your system's credential store and is never included in JSON or gist backups.

![GitHub API token section](images/settings-github-token.png)
*Figure: the GitHub API token section.*

## Where settings are saved

Settings are stored in `settings.json` inside Updainium's configuration folder. See [Configuration Reference](Configuration-Reference) for the file locations on each operating system.
