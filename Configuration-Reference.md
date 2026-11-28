# Configuration Reference

Updainium stores its settings and customizations in one configuration folder. Most of these files are created and updated by the app. You can also edit them by hand through the [Command Palette](Command-Palette).

## Configuration folder

| System | Configuration folder |
| --- | --- |
| macOS | `~/Library/Application Support/com.livrasand.updainium` |
| Linux | `~/.config/com.livrasand.updainium` |
| Windows | `%APPDATA%\com.livrasand.updainium` |

## Files and folders

| Name | Type | Purpose |
| --- | --- | --- |
| `settings.json` | file | Main settings: tracked apps, startup and background options, backup selections, and plugin settings. |
| `keymap.json` | file | Keyboard shortcuts, mapping command IDs to key combinations. See [Keyboard Shortcuts](Keyboard-Shortcuts). |
| `styles.css` | file | Optional CSS applied at startup. See [Custom CSS](Custom-CSS). |
| `init.js` | file | Optional script run at startup. See [Startup Scripts](Startup-Scripts). |
| `theme` | file | Plain text file with the name of the active theme, such as `dracula.css`. See [Themes](Themes). |
| `themes/` | folder | Installed `.css` theme files. |
| `plugins/` | folder | Installed plugins. See [Plugins](Plugins). |

Open `settings.json`, `keymap.json`, `styles.css`, or `init.js` from the command palette with **Open settings.json**, **Open keymap.json**, **Open styles.css**, or **Open init.js**. Each opens in your default text editor.

## settings.json

The file has this structure:

| Key | Type | Meaning |
| --- | --- | --- |
| `version` | number | Format version. Currently `1`. |
| `sources` | array | Tracked apps. |
| `backgroundEnabled` | boolean | Keep running in the system tray when the window is closed. |
| `startOnLogin` | boolean | Start Updainium when you sign in. |
| `mainBackups` | object | The selected main gist for each GitHub account login. |
| `plugins` | object | Settings used by plugins and some built-in features, stored under the `plugins.*` namespace. |

Some built-in options are stored in `plugins`. For example, release notes translation uses `plugins.releaseNotes.enabled` for the on/off state and `plugins.releaseNotes.language` for the preferred language code.

When `settings.json` is missing, Updainium creates it, migrating any settings from older versions. When the file cannot be read or parsed, Updainium falls back to default settings.

Updainium writes the whole file from memory each time it saves. If you edit `settings.json` by hand, close Updainium first so your changes are not overwritten.

## keymap.json

The file maps a command ID to a combination:

```json
{
  "command.palette": "mod+shift+p",
  "source.check": "ctrl+shift+u"
}
```

Commands that are not listed keep their default shortcuts. See [Keyboard Shortcuts](Keyboard-Shortcuts) for the modifier names that are accepted.

## Backups

Backup files are separate from `settings.json`. They are created with **Export JSON** and are described in [Backups and Restore](Backups-and-Restore). They do not include tokens, downloaded files, or release caches.
