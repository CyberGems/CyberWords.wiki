**English** · [Español](Keyboard-Shortcuts-es)

# Keyboard Shortcuts

## Default global shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+Shift+D` | Look up the word under the cursor |
| `Ctrl+Shift+F` | Open the search panel |

Both are global because they must work while another application has focus. Both are configurable in **Settings → Shortcuts**, and CyberWords rejects a combination that another app already holds.

## Optional click gesture

| Gesture | Action |
|---|---|
| `Alt` + click | Look up the word under the pointer (default) |
| `Ctrl` + click | Same, if selected in Settings |
| `Shift` + click | Same, if selected in Settings |

Alt is the default because Ctrl+Click and Shift+Click already have meanings in browsers and editors. The gesture is opt-in and consumes the click: the application underneath does not receive it. With Right as the mouse button, the target app's context menu does not open. Unmodified clicks are never touched, and a movement beyond a few pixels is treated as a drag and ignored. See [Capture Methods](Capture-Methods).

## In the panel

`Escape` dismisses the panel unless it was pinned. The pin button in the header keeps it open while you work. Terms and synonyms in a result can be clicked to copy them.

## Conflicting shortcuts

When a combination is already registered by another application, Settings reports it with **Another app is already using that combination** and does not save it. Use a different combination rather than forcing the change.
