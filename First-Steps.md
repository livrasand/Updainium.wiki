# First Steps

This guide takes you from installing Updainium to opening the installer for your first tracked app. You need Updainium running first; see [Installation](Installation).

You will need the HTTPS URL of a public repository on GitHub, GitLab, Gitea, Forgejo, or Codeberg. The app's developer should publish its installers as release assets, for example `https://github.com/livrasand/Updainium`.

## Step 1: Add a source

1. Open Updainium and click the **Add** button in the library.
2. Paste the repository URL into **Source URL of the application**.
3. Optionally, drag an installed app, executable, or package-owned file onto the window. Updainium uses it to identify the app and fill in the installed app identifier.
4. Click **Add application**.

Updainium then reads the latest release from that page. For the rules that apply to URLs and the optional fields, see [Adding Applications](Adding-Applications).

## Step 2: Choose the asset

Updainium detects your operating system and architecture automatically and selects the installer that fits your system. If you want a specific format, set a **File extension** such as `.exe`, `.msi`, `.dmg`, `.AppImage`, `.deb`, or `.rpm`. Leave it empty to use the automatic match.

To see which file was selected, open the app from the library. The **Latest release** card shows the asset name and the detail view lists the matching files. For how selection works, see [Downloads and Verification](Downloads-and-Verification).

## Step 3: Review and install

1. Open the app and check the **Latest release** version, the **Release notes**, and the **Hash certificate** section. See [Release Information](Release-Information).
2. Click **Download release asset**, or **Install** or **Update** from the app's action button, when you are ready.
3. Updainium downloads the file, checks it against the published SHA-256 checksum when the source provides one, and opens the installer.
4. Finish the installation in the installer window.

Updainium never installs or updates anything without your confirmation. It only starts a download and opens an installer after you click one of these buttons, and it does not run an unattended installation.

## Where to go next

- [Updating Your First Application](Updating-Your-First-Application) explains what happens when a newer release appears.
- [Application Library](Application-Library) explains search, filters, and sorting.
- [Managing Applications](Managing-Applications) covers editing, rechecking, and removing apps.
