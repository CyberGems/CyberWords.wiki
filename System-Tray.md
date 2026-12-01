**English** · [Español](System-Tray-es)

# System Tray

CyberWords runs as a single-instance tray application. It does not open a main window at startup, and closing a panel never exits the app.

## Tray menu

| Item | Action |
|---|---|
| **Look up word under cursor** | Same as the global capture shortcut |
| **Search a word…** | Opens the search panel |
| **Settings** | Opens Settings |
| **Check for updates…** | Checks the update channel; becomes **Update to vX.Y.Z** when a release is waiting |
| **Quit CyberWords** | Exits the app |

The update entry changes as soon as the state changes, so the menu always shows whether something is waiting. See [Updates](Updates).

## Panel behaviour

A lookup opens a borderless panel next to the pointer, on the monitor that has the pointer. It is always on top but does not steal focus: you can keep typing in the application you were reading. The panel flips to the other side when it would overflow the work area.

## Singleton

Only one instance runs at a time. Starting CyberWords again brings the existing instance to the tray instead of opening a second copy.
