# Architecture and Compatibility

This page covers which operating systems and architectures Updainium supports, how it matches release assets to your machine, and what a developer needs to build it. For the component layout, see [Architecture Overview](Architecture-Overview).

## Supported operating systems

Updainium runs on **Windows**, **macOS**, and **Linux**. Which installer it can pick depends on the formats each developer publishes.

| OS | Formats Updainium recognizes | Platform guide |
| --- | --- | --- |
| Windows | `.msi`, `.exe`, `.zip` | [Windows](Windows) |
| macOS | `.dmg`, `.pkg` | [macOS](macOS) |
| Linux | `.AppImage`, `.deb`, `.rpm` for tracked apps; Flatpak bundle (beta) to install Updainium itself | [Linux](Linux) |

Updainium is not intended for OS packages, drivers, or Android APKs, and it is not a replacement for apt, dnf, winget, or Homebrew.

The project does not document a minimum operating system version. Check the release notes for the version you install.

### Linux distributions and desktop environments

"Supported" is tiered — see the [Linux](Linux) page for the full definition:

- **Built and verified in CI:** Ubuntu 22.04 (`.deb`/`.AppImage`, x64 and ARM64 cross-build); Flatpak on the `org.gnome.Platform//51` runtime.
- **Format auto-detection:** Debian-family IDs (Debian, Ubuntu, Mint, Pop!_OS, elementary, Zorin, Deepin, Kali, MX, antiX, Voyager, Pardus, Trisquel) prefer `.deb`; RPM-family IDs (Fedora, RHEL, CentOS, Rocky, AlmaLinux, SUSE/openSUSE, Mageia, Mandriva, Amazon Linux, Azure Linux, Nobara, Ultramarine) prefer `.rpm`, matched against `ID`/`ID_LIKE` in `/etc/os-release`. Everything else falls back to `.AppImage`.
- **Desktop environments:** none is certified; there is no per-DE test matrix yet. Integration goes through `xdg-open`/`gio`/`kde-open`, desktop portals, the Secret Service, and a `StatusNotifierWatcher` tray host — environment-specific behavior is best-effort until testing exists.

**PackageKit is optional.** The Linux-only `org.freedesktop.PackageKit` D-Bus service backs only the Settings → Native packages actions and, inside the Flatpak sandbox, host-side identification/installation (where `dpkg`/`rpm`/`pkexec` are unreachable). Each action requires the local backend to advertise the role; without PackageKit, downloads open in the system installer and nothing else changes.

## Architectures

Each tracked app has an architecture setting:

| Value | Matches assets named |
| --- | --- |
| `auto` (default) | The architecture of the host system |
| `x86_64` | `x86_64`, `amd64`, `x64` |
| `aarch64` | `aarch64`, `arm64`, `armv8` |
| `x86` | `x86` |
| `arm` | `arm` |

The settings screen labels `x86_64` as Intel and AMD 64-bit, and `aarch64` as Apple Silicon or ARM64. Any other value is normalized to `auto`.

## How asset matching works

When you check a source, Updainium selects one asset from the release using these rules:

1. **Explicit extension first.** If you set a preferred extension for the app, such as `.AppImage`, Updainium keeps only assets with that extension. Matching is case-insensitive, and a missing leading dot is added.
2. **Native formats next.** Without an explicit extension, Updainium checks the native formats for the host OS in preference order. For Windows, that is `.msi`, `.exe`, then `.zip`.
3. **Executable fallback.** If no native format matches, Updainium can use an extensionless executable whose name identifies the host OS.
4. **Exclusions.** Assets that name another OS, name an architecture that contradicts the host, or carry an extension from another platform are never chosen automatically.

When the source publishes a SHA-256 checksum for an asset, it is carried with the asset so that the download can be verified. See [Downloads and Verification](Downloads-and-Verification).

## Version comparison

Updainium compares versions by their numeric parts rather than by strict semver. This handles tags that are not valid semver, such as `v2024.10.1-RELEASE`. Versions that differ only by trailing zeros, such as `1.2` and `1.2.0`, are treated as equal. An update is offered only when the latest version is strictly greater than the installed version.

## Source requirements

A source must be a valid repository URL:

- It must use **HTTPS**.
- It must not contain a username or password.
- It must include at least an owner and a repository name.
- It must not duplicate a source that is already in your catalog. Comparison ignores case and surrounding whitespace.

Only public repositories with published releases are supported. See [Supported Providers](Supported-Providers) for provider-specific URL forms.

## For developers

### Requirements

- Node.js and npm, for the SvelteKit frontend.
- Rust and Cargo, for the Tauri backend.
- On Linux, the WebKitGTK 4.1 development packages (`libwebkit2gtk-4.1-dev`), as used in the project's CI workflow.

### Common commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the SvelteKit dev server on port 1420. |
| `npm run tauri dev` | Start the desktop app with the dev server. |
| `npm run build` | Build the static frontend into `build/`. |
| `npm run check` | Run `svelte-check` type checking. |
| `npm test` | Run the Node unit tests in `tests/`. |
| `npm run test:rust` | Run the Rust tests with Cargo. |

### Tauri configuration

The main window starts hidden and is 1180 by 780 pixels. The app registers the `updainium` deep-link scheme. The bundler builds all targets, with custom macOS DMG settings and Windows NSIS and WiX settings in `src-tauri/tauri.conf.json`. Permissions for the main window are granted in `src-tauri/capabilities/default.json`. Filesystem access in those capabilities is limited to the app configuration directory.

## See also

- [Architecture Overview](Architecture-Overview)
- [Security Model](Security-Model)
- [Troubleshooting by Platform](Troubleshooting-by-Platform)
