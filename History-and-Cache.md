**English** · [Español](History-and-Cache-es)

# History & Cache

CyberWords keeps a local SQLite database called `cyberwords.db`. It stores your settings, the lookup cache and the searchable history.

## Profile location

| Build | Location |
|---|---|
| Installed | `%APPDATA%\CyberWords` |
| Portable | A `data` folder beside `CyberWords.exe` |

**Settings → Data → Profile location** shows the active path and lets you copy it.

## Lookup cache

Answers are cached for **30 days**. A word you have already looked up is answered instantly from the cache and remains readable when a provider is down. **Settings → Data → Clear lookup cache** removes the cached answers without deleting your history.

A cached answer belongs to the set of sources that produced it. Turning a source off in **Settings → Sources** makes its cached cards unreachable, so the word is asked again without that service. The app also stamps the cache with a schema version: when an update changes what a stored answer means, entries written by the previous version are dropped at startup and never served.

## History

Every lookup appears in **History**, newest first. You can:

- filter the list or search it by word;
- delete a single entry, after a confirmation that names the word;
- mark an entry as **Saved**, which keeps it even when the history is trimmed or cleared;
- choose how many entries to keep in **Settings → Data → History entries to keep**;
- clear everything except saved words with **Clear history** in the History toolbar.

The confirmation for **Clear history** states that saved words are kept, so it is safe to use while building a personal word list.

## Backups and removal

There is no cloud sync and no backup service. The database only leaves the computer if you copy it yourself. To remove all app data, delete the profile folder shown in Settings. Uninstalling the application does not delete that folder.
