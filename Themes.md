# Themes

A theme changes the colors and surfaces of Updainium's interface. A theme is a single `.css` file that overrides a small set of color variables. Themes run in the app's WebView and do not change the Rust backend.

## Light and dark examples

The library and Settings views look like this in the light and dark variants:

![Library view in the light variant](images/theme-light-library.png)
*Figure: the library view in the light variant.*

![Settings view in the light variant](images/theme-light-settings.png)
*Figure: the Settings view in the light variant.*

![Library view in the dark variant](images/theme-dark-library.png)
*Figure: the library view in the dark variant.*

![Settings view in the dark variant](images/theme-dark-settings.png)
*Figure: the Settings view in the dark variant.*

## Where themes are stored

Themes live in Updainium's configuration folder:

| System | Configuration folder |
| --- | --- |
| macOS | `~/Library/Application Support/com.livrasand.updainium` |
| Linux | `~/.config/com.livrasand.updainium` |
| Windows | `%APPDATA%\com.livrasand.updainium` |

Inside that folder:

- `themes/` holds the installed `.css` theme files.
- `theme` is a plain text file that contains the file name of the active theme, for example `dracula.css`.

## Install and manage themes

Open the [Command Palette](Command-Palette) with **Cmd+Shift+P** on macOS or **Ctrl+Shift+P** on Windows and Linux, then use:

- **Install local theme…**: choose a `.css` file. It is copied into `themes/` and applied immediately.
- **Select theme…**: switch to another installed theme.
- **List installed themes**: shows the installed themes and marks the active one.
- **Uninstall theme…**: deletes a theme file from `themes/`.

## Write a theme

A theme overrides the `--up-*` variables on `:root`. Here is a short example:

```css
:root {
  --up-bg: #282a36;
  --up-surface: #343746;
  --up-text: #f8f8f2;
  --up-accent: #bd93f9;
}
```

A complete theme should set all nine variables. See [Custom CSS](Custom-CSS) for the full list and for how `styles.css` overrides interact with themes.

## Safety

Install only themes you trust. Themes and [startup scripts](Startup-Scripts) run in the WebView, and the GitHub tokens that Updainium stores stay in the operating system's credential store, so custom styles do not receive them.
