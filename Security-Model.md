# Security Model

This page describes what Updainium does to protect you and your machine, where its limits are, and how the pieces fit together. It is written for users who want to understand the trust model and for developers working on the security-relevant code.

To report a vulnerability, follow the instructions on the [Security](Security) page. Do not open a public issue for it.

## Design promises

Updainium is built around these rules, as stated in the project README:

- **No silent updates.** Updainium never downloads and installs an update on its own. You review the release and approve the download.
- **No unattended installs.** Updainium opens the installer. It does not run an installation silently.
- **No telemetry and no account.** There is no analytics endpoint and no proprietary backend. Network requests are limited to release checks, downloads, and the GitHub backup features you turn on.
- **Direct sources only.** Release data and files come from the developer's own release page.

## Installing safely

1. Updainium opens the installer only after you approve it.
2. If the tracked app is running, Updainium asks it to close gracefully. If the app does not exit, the update stops and you close the app yourself.
3. Updainium does not install itself. Close Updainium before you run its installer.

The backend also refuses to quit or relaunch Updainium itself through its process commands.

## Download integrity

- Downloads use **HTTPS only**.
- When a provider publishes a SHA-256 checksum for an asset, Updainium computes the hash of the downloaded file and compares it. The comparison result is shown with the release.
- If the hash does not match, Updainium does not open the file.
- If no checksum is published, the download is marked as unavailable for verification.

A checksum published on the same release page confirms that your file matches what the developer published. It does not confirm that the developer or the software is trustworthy. Updainium does not create, own, or independently verify the software it downloads. Evaluate software before you run it.

### Unsigned builds

Updainium's own builds have these limits:

- The **macOS** build is ad-hoc signed but not notarized, so Gatekeeper may warn on first launch.
- The **Windows** installers are not Authenticode-signed, so SmartScreen may warn.

Verify the SHA-256 checksum before you bypass either warning.

## Credentials

GitHub tokens are stored in the operating system's credential store:

| Platform | Store |
| --- | --- |
| macOS | Keychain |
| Windows | Credential Manager |
| Linux | Secret Service, such as GNOME Keyring or KWallet |

- Tokens are not stored in `localStorage`.
- Tokens are not written to backup files, JSON exports, or Gists.
- Saved credentials are loaded when you open Settings. Disconnecting removes both the saved and the in-memory credentials.
- Token validation and request cancellation are handled in the Rust backend.

## Gist backups are public

Backups stored as GitHub Gists are **public by design**. Anyone who has the Gist URL can read the contents, although search engines do not index Gists.

- Do not share Gist URLs you use for backups.
- Do not put passwords, tokens, or other sensitive secrets in a backup.
- For a private backup, export the settings to a local JSON file instead.

The backend also enforces these limits:

- A backup is limited to **5 MB**.
- Updainium compares the revision you reviewed with the revision currently in the Gist, and rejects a mismatch instead of silently continuing.
- Revision identifiers must be 40 hexadecimal characters.

## Tauri permissions

Tauri uses capability files to decide what the frontend may call.

- The permissions in `src-tauri/capabilities/default.json` apply to the **main window** only.
- Filesystem access is limited to the app's configuration directory and a short list of files and folders inside it: `settings.json`, `keymap.json`, `styles.css`, `init.js`, `plugins/`, and `themes/`.
- Dialog, opener, and autostart permissions are granted to match the features that use them.
- The webview's Content Security Policy is set in `src-tauri/tauri.conf.json`.

## Deep links and process commands

- Only the `updainium://` scheme is accepted. Unrecognized routes are ignored.
- Each deep-link payload is capped at **2 MiB**. Larger payloads are logged and skipped.
- Process commands validate app names and identifiers before they run. Names may contain only letters, digits, spaces, `.`, `-`, and `_`. Launch paths may not contain control characters.

## Plugins, themes, and startup scripts are trusted code

Plugins, themes, `init.js`, and custom CSS are **not sandboxed**. They run inside the WebView with the same access as the application UI, including network access through `fetch`, local storage, and the Tauri commands allowed by the capability files.

The provider documentation states these boundaries for plugins:

- Release-check network requests connect only to the URLs that a provider returns from `repoApiUrl` and `releaseApiUrls`.
- Plugins cannot change the Rust backend, the capability set, or the installed application files through the provider or command interface.

These are documented rules, not a sandbox. Install only code you have reviewed. See [Plugin Development](Plugin-Development) and [Supported Providers](Supported-Providers).

## Summary for users

- Updainium does not install anything without your approval.
- Verify checksums when the source publishes them.
- Keep GitHub Gist backups free of secrets.
- Install only plugins and themes you trust.

## Related pages

- [Security](Security): how to report a vulnerability.
- [Architecture Overview](Architecture-Overview): where these components live.
- [Downloads and Verification](Downloads-and-Verification): the user-side checksum steps.
