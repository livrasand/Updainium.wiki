# Adding Applications

To track an app, you add its source: the repository where its developer publishes releases. Updainium then follows that page for new versions.

![The Add an app form with fields for the source URL, installed app identifier, file extension, and architecture](images/add-app-dialog.png)
*Figure: the Add an app form. Only the source URL is required.*

## Supported sources

Updainium reads releases from these providers:

- **GitHub** (`github.com`).
- **GitLab** (`gitlab.com` and self-hosted GitLab instances).
- **Gitea and Forgejo**, including Codeberg (`codeberg.org`) and self-hosted instances.

Other forges are not built in. You can add them with a local plugin; see [Plugins](Plugins).

Updainium is designed for public release pages. Private repository access is not a documented feature.

## Add an app by URL

1. Click **Add** in the library.
2. Paste the repository URL into **Source URL of the application**. For example: `https://github.com/livrasand/Updainium`.
3. Fill in the optional fields if you need them (see below).
4. Click **Add application**.

## Add an app by dragging it in

Instead of typing, you can drag an installed app, an executable, or a package-owned file onto the Add an app window. Updainium identifies the app and fills in the **Installed app/package identifier** field. You can also click **Identify ID** or **Choose app** next to the field.

## Optional fields

- **Installed app/package identifier.** The identifier Updainium uses to find the app on your device. Leave it empty if you do not want Updainium to check the installed version.
- **File extension.** The file type to follow, such as `.AppImage`, `.zip`, `.exe`, `.msi`, `.dmg`, `.deb`, or `.rpm`. If you leave it empty, Updainium chooses the installer for your system automatically.
- **Architecture.** **Automatic (this device)** is the default. You can choose a specific architecture if the developer publishes builds for several.

You can change these fields later. See [Managing Applications](Managing-Applications) for editing.

## Rules for the source URL

Updainium checks the URL before it adds the app:

- It must use **HTTPS**.
- It must not contain a username or password.
- It must point to a repository, so the path needs at least an owner and a repository name.
- The same repository cannot be added twice. Updainium compares URLs without regard to case.

The path check only confirms the URL's shape. It does not check whether the repository is public.

## Rules for the file extension

- Updainium adds the leading dot if you leave it out, so `zip` becomes `.zip`.
- Extensions are matched without regard to case, so `.AppImage` and `.appimage` are the same.
- The extension may contain letters, numbers, and dots, such as `.tar.gz`.
- If the value is not a valid extension, Updainium shows an error and does not add the app.

## After you add the app

Updainium reads the latest release and selects an installer for it. Open the app from the library to check the version and the selected file. Then follow [Downloads and Verification](Downloads-and-Verification) to download and install it.
