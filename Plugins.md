# Plugins

Plugins extend Updainium without changing the app itself. A plugin can add a provider for another code-hosting service, new command palette commands, and keyboard shortcuts. GitHub, GitLab, and Gitea/Forgejo are built in. Plugins can add other forges, such as Codeberg or Sourcehut, through the Gitea/Forgejo provider or their own provider.

> Plugins are trusted code. They run in the app's WebView, and Updainium does not sandbox them. Install only plugins you have read and trust.

## Install a plugin

1. Open the [Command Palette](Command-Palette) and run **Install local plugin…**.
2. Choose a `.js` plugin file.
3. Updainium copies the file into its `plugins` folder and loads it. A message confirms the install.

This command accepts a single `.js` file. A plugin that is a folder with an `updainium.json` manifest must be copied into the `plugins` folder yourself. If a plugin does not appear, restart Updainium and check the troubleshooting list below.

## List installed plugins

Run **List installed plugins** from the command palette. Updainium shows the names of the installed plugins, or "No plugins are installed."

## Uninstall a plugin

1. Run **Uninstall plugin…**.
2. Choose the plugin file from the `plugins` folder.
3. Confirm. The plugin file is removed, and its commands and providers stop loading.

The uninstall command works only with single-file plugins that sit directly in the `plugins` folder.

## Plugin folder

Plugins are stored in a `plugins` folder inside the configuration folder:

| System | Plugins folder |
| --- | --- |
| macOS | `~/Library/Application Support/com.livrasand.updainium/plugins` |
| Linux | `~/.config/com.livrasand.updainium/plugins` |
| Windows | `%APPDATA%\com.livrasand.updainium\plugins` |

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The plugin does not appear | The plugin's files are in the `plugins` folder. For a folder plugin, `updainium.json` has a valid `id`. The `engines.updainium` requirement matches your Updainium version. |
| The plugin appears but never matches a repository | Its provider's `match` function returns `true` only for the right host. |
| A plugin command does not appear | The command has an `id`, a `title`, and a `run` function. Open the command palette to check. |
| A built-in provider or command stopped working | A plugin is using the same `id`. Remove the plugin or change its `id`. |
| The plugin fails when loading | The files contain valid JavaScript, and the paths in `updainium.json` exist. |

Plugins that are invalid or incompatible are skipped, and the other plugins still load.

To write a plugin, see [Plugin Development](Plugin-Development).
