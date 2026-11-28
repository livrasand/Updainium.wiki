# Glossary

**Architecture preference**
The per-app setting (`auto`, `x86_64`, `aarch64`, `x86`, or `arm`) that controls which release asset is chosen. `auto` uses your device's architecture.

**Asset**
A file attached to a release, such as an installer or archive. Updainium selects one asset per tracked app and downloads it.

**Background mode**
An optional setting that keeps Updainium running in the system tray. It is off by default.

**Backup file**
A versioned JSON export, usually named `updainium-settings.json`, that holds portable settings and tracked sources. It leaves out caches, download paths, and credentials. It is limited to 5 MB.

**Deep link**
An `updainium://` link that asks the app to take an action, such as adding a source or refreshing. The validated actions are `add`, `app`, `apps`, and `refresh`.

**Download phase**
One of the four steps shown while an update runs: `closing`, `downloading`, `verifying`, or `opening`.

**Gist backup**
A backup stored in a GitHub Gist. Gists are public by design, so anyone with the URL can read them.

**Hash certificate**
The checksum comparison shown in an app's details. It shows the SHA-256 value the source published next to the hash of the file you downloaded.

**Installed version**
The version of an app that is installed on your computer. Updainium detects it where it can, or you can enter it manually.

**Keyring (OS credential store)**
The secure storage where GitHub tokens are kept: macOS Keychain, Windows Credential Manager, or Linux Secret Service.

**Library**
The main view that lists your tracked apps, with search, filters, sorting, and update badges.

**Main backup**
The Gist that is used as the active backup for a GitHub account when the account has more than one backup.

**Platform**
Your operating system and architecture. Updainium uses them to choose the matching asset.

**Plugin**
A local extension, either a folder with an `updainium.json` manifest or a single `.js` file. A plugin can add providers, commands, and keybindings.

**Preferred extension**
A per-app file extension, such as `.exe`, `.AppImage`, or `.zip`. Only assets with that extension are considered.

**Provider**
The integration that reads releases from one forge, such as GitHub, GitLab, or Gitea and Forgejo.

**Resume session**
The saved state that records whether an app was running before an update and which version is being installed. It is used to reopen the app after the update.

**Revision**
A saved version of a Gist backup, identified by a 40-character hexadecimal ID. Updainium checks that the revision you reviewed is still current before it uploads.

**Tracked source**
An app entry in your catalog. It stores the repository URL, the selected asset, and the latest version and check state.

**Trusted code**
Themes, `init.js`, and plugins. They run inside the app with the same access as the UI and are not sandboxed.
