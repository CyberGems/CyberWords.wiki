**English** · [Español](System-Tray-es)

# System Tray

CyberWords runs as a single-instance tray application. It does not open a main window at startup, and closing a panel never exits the app.

## Tray menu

Left-click the tray icon to open the search panel directly; right-click it to open this in-panel menu.

| Item | Action |
|---|---|
| **Search a word…** | Opens the search panel |
| **History…** | Opens the history view |
| **Settings…** | Opens Settings |
| **Help** | Submenu with **Keyboard shortcuts**, **Show welcome guide** and **Pin icon to taskbar...** |
| **Keep panel open** / **Allow closing** | Pins the panel so it survives a click outside, or lets it close on blur again |
| **Check for updates…** / **Update to vX.Y.Z** | Checks the update channel; becomes the waiting version when a release is available |
| **Close menu** | Dismisses the menu without changing the panel |
| **Quit CyberWords** | Exits the app |

There is no "look up word under cursor" row: the pointer sits on the menu while you click it, so the menu cannot read the word you meant. Use `Alt+Shift+D` over the word, or open **Search** and type it.

The update entry changes as soon as the state changes, so the menu always shows whether something is waiting. See [Updates](Updates).

Hovering the tray icon shows CyberWords and your current lookup shortcut in the tooltip. The pin tip opens in its own passive window beside the tray without taking focus from the active app, so you can read it and dismiss it with its own buttons; reopen it from **Help → Pin icon to taskbar...**.

## Panel behaviour

A lookup opens a borderless panel next to the pointer, on the monitor that has the pointer. It is always on top and takes keyboard focus when it opens so you can type or use its shortcuts immediately. The panel flips to the other side when it would overflow the work area.

## Singleton

Only one instance runs at a time. Starting CyberWords again brings the existing instance to the tray instead of opening a second copy.
