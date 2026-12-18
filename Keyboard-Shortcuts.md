**English** · [Español](Keyboard-Shortcuts-es)

# Keyboard Shortcuts

## Default global shortcuts

| Shortcut | Action |
|---|---|
| `Alt+Shift+D` | Look up the word under the cursor |
| `Alt+Shift+F` | Open the search panel |

Both are global because they must work while another application has focus. Both are configurable in **Settings → Shortcuts**. If Windows refuses a combination because another app already holds it, the setting is saved but the shortcut does not fire.

## Optional click gesture

| Gesture | Action |
|---|---|
| `Alt` + click | Look up the word under the pointer (default modifier; enable the gesture first) |
| `Ctrl` + click | Same, if selected in Settings |
| `Shift` + click | Same, if selected in Settings |

The gesture is off by default. Once you enable it, Alt is the default modifier because Ctrl+Click and Shift+Click already have meanings in browsers and editors. It consumes the click: the application underneath does not receive it. With Right as the mouse button, the target app's context menu does not open.
Unmodified clicks are never touched, and a movement beyond a few pixels is treated as a drag and ignored. See [Capture Methods](Capture-Methods).

## Keyboard shortcuts sheet

The shortcuts sheet lists every CyberWords shortcut by group, including your current global hotkeys. Open it with `Alt+K`, from the header **Help** menu, or from the **Keyboard shortcuts** row in the tray menu.

The sheet supports search, filters entries as you type, and clears the query before closing with `Escape`. Close it with `Escape`, its close button, or a click outside.

## In the panel

`Escape` dismisses the panel unless it was pinned. The pin button in the header keeps it open while you work. Terms and synonyms in a result can be clicked to copy them.

The header buttons also answer to a local shortcut. These work only while the panel has focus, and each tooltip shows its chord.

| Shortcut | Action |
|---|---|
| `Alt+K` | Open the keyboard shortcuts sheet |
| `Alt+P` | Pin or unpin the panel |
| `Alt+H` | Open history |
| `Alt+S` | Open settings |
| `Alt+B` | Back to the search view |
| `Alt+W` | Close the panel |

## Settings

| Shortcut | Action |
|---|---|
| `Ctrl+F` | Focus and select the settings search field unless a shortcut recorder has focus |
| `Escape` | Clear a non-empty search query first, or return to the search view when the query is empty |
| `Enter` / `Space` | Activate the focused button or switch |

While a shortcut recorder field is focused, it captures the next key combination and owns the keyboard, including `Ctrl+F` and `Escape`.

## Conflicting shortcuts

When Windows refuses a combination because another application already holds it, the setting is saved but the shortcut does not fire. The app does not detect the conflict for you, so pick a different combination.
