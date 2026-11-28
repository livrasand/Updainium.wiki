# Introduction

Updainium is a free, open-source desktop application updater for Windows, macOS, and Linux. It follows the release pages of the apps you track, tells you when a new version is available, picks the installer that matches your operating system and architecture, verifies the published SHA-256 checksum when the source provides one, and opens the installer only after you approve it.

Updainium is meant for standalone apps that developers publish directly on their release pages, such as AppImages, standalone EXE or MSI installers, and DMG files.

## How it works

1. **Add a source.** Paste the HTTPS URL of a repository on GitHub, GitLab, Gitea, Forgejo, or Codeberg, including self-hosted instances.
2. **Check for releases.** Updainium reads the latest release directly from the developer's page. There is no middleman repository.
3. **Choose the asset.** Updainium selects the installer for your system, or uses the file extension you set.
4. **Review and install.** You read the release notes, start the download, and Updainium opens the installer once the file is ready. You finish the installation yourself.

See [First Steps](First-Steps) for a walkthrough and [Installation](Installation) for how to get Updainium running.

## What Updainium is

- **Source-based.** It talks to each app's release page, not to a central catalog of packages.
- **No account, no telemetry.** It needs no account and sends no analytics.
- **Approval-based.** Nothing is installed silently. Every installation starts with your action.
- **Cross-platform.** The same workflow runs on Windows, macOS, and Linux.

## What Updainium is not

- **Not a package manager.** It does not replace apt, dnf, pacman, winget, or Homebrew, and it does not manage apps that come from your system's repositories.
- **Not for OS packages, drivers, or Android APKs.**
- **Not for fully unattended updates.** Updainium opens installers for you to complete.

## Who it is for

- Developers and power users who install desktop apps from GitHub, GitLab, Gitea, Forgejo, or Codeberg releases.
- People who work across Windows, macOS, and Linux and want one update workflow.
- Anyone who prefers to read release notes and approve each installer instead of accepting background updates.
- Maintainers who publish installers as release assets and want users to be able to verify them.

## Where to go next

- [Installation](Installation): download Updainium for your platform.
- [First Steps](First-Steps): add your first app.
- [Application Library](Application-Library): learn the main screen.
- [Downloads and Verification](Downloads-and-Verification): understand how files are downloaded, checked, and opened.
