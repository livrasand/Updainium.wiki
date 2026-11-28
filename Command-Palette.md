# Command Palette

The command palette is a searchable list of Updainium actions. Open it with **Cmd+Shift+P** on macOS, or **Ctrl+Shift+P** on Windows and Linux.

![Command palette](images/command-palette.png)
*Figure: the command palette, listing commands with their categories on the right.*

## Using the palette

- Type to filter the list. Each command also has hidden keywords, so searching for a word like "css" or "plugin" can find related commands.
- Use the arrow keys to move through the list, **Enter** to run the selected command, and **Esc** to close the palette.
- If a command fails, Updainium shows the error as a notification.

## Commands

The commands that appear depend on the screen you are on.

**Library**

- **Add app…** opens the form for adding an app.
- **Check all updates** checks every tracked app.
- **Open settings** opens [Settings](Settings-and-Preferences).
- When an app is selected: **Check updates**, **Check installed version**, an install or update action, **Open downloaded installer**, **Edit**, and **Remove from library**, each for that app.

**Settings**

- **Back to apps**, **Export settings**, **Import settings**, and **Load GitHub backups**. These are available only when Updainium is not busy with another operation.

**Plugins**

- **Install local plugin…**, **List installed plugins**, and **Uninstall plugin…**. See [Plugins](Plugins).

**Themes**

- **Install local theme…**, **List installed themes**, **Select theme…**, and **Uninstall theme…**. See [Themes](Themes).

**Advanced**

- **Open settings.json**, **Open keymap.json**, **Open styles.css**, and **Open init.js**. Each opens the file in your default editor. If the file does not exist, Updainium creates it first. See [Startup Scripts](Startup-Scripts) and [Custom CSS](Custom-CSS).

To assign a keyboard shortcut to a command, see [Keyboard Shortcuts](Keyboard-Shortcuts).
