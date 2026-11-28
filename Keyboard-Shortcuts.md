# Keyboard Shortcuts

Updainium has two default keyboard shortcuts. You can change them in `keymap.json`.

## Default shortcuts

| Action | macOS | Windows and Linux | When it works |
| --- | --- | --- | --- |
| Open or close the command palette | Cmd+Shift+P | Ctrl+Shift+P | Anywhere in the app |
| Check updates for the selected app | Ctrl+Shift+U | Ctrl+Shift+U | Only when an app is selected |

Inside the command palette, **Esc** closes the palette.

Shortcuts do not run while you are typing in a text field, a text area, or a dropdown, so you can type freely in forms.

## Customize shortcuts

Shortcuts are stored in `keymap.json` in Updainium's configuration folder. To open it, run **Open keymap.json** from the [Command Palette](Command-Palette). If the file is missing, Updainium creates it.

The file is a JSON object that maps a command ID to a key combination:

```json
{
  "command.palette": "mod+shift+p",
  "source.check": "ctrl+alt+u"
}
```

Some notes on writing combinations:

- `mod` means Cmd on macOS and Ctrl on Windows and Linux. `cmd` and `command` mean the Meta key (Cmd on macOS, the Windows key on Windows). `ctrl`, `alt`, and `shift` are also accepted.
- Letters are case-insensitive, and modifiers are sorted automatically, so `shift+mod+p` and `mod+shift+p` are the same.
- Commands you leave out keep their default shortcut.
- Each combination should belong to one command. If two commands share a combination, only one of them runs.
- [Plugins](Plugins) can also add their own keyboard shortcuts.
