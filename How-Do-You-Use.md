**English** · [Español](How-Do-You-Use-es)

# How Do You Use CyberWords?

CyberWords starts in the system tray. There is no main window to close, and the panel only appears when you ask for a word.

## Use the tray menu

Right click the tray icon to open the menu. The app draws it itself, so it matches the panel in every theme.

- A left click opens the search panel directly; the menu is on the right click.
- **Search** and **History** open those views. There is no "word under the cursor" row: the pointer sits on the menu while you click it, so the menu cannot read the word you meant. Use `Alt+Shift+D` over the word, or open **Search** and type it.
- The pin row states what the panel does. **Keep panel open** pins it so it survives a click outside; the same row then reads **Allow closing**, which lets it close on blur again.
- The update row shows the version waiting to install, or **Check for updates** when there is none.
- **Quit CyberWords** closes the app.

Click outside the menu, or press `Escape`, to dismiss it without changing the panel.

## Look up a word while you read

1. Put the pointer over a word in a browser, a document, an email or a chat.
2. Press `Alt+Shift+D`.
3. Read the card in the panel next to the pointer. The panel says which capture method was used and how long it took.
4. Press `Escape` to dismiss it, or click the pin if you want it to stay open while you compare results.

The word is selected in the source application while the panel is open when that app exposes an accessible text range. Chromium, Edge and Office normally do; classic Win32 controls and Firefox often do not, and nothing fails in that case.

## Type a word yourself

1. Press `Alt+Shift+F` to open the search panel.
2. Type a word or a short phrase and choose the target language.
3. Press `Enter` to look it up.

This route is also the one to use in terminals, games and other places where there is no accessibility tree.

## Read the card

The card groups the part of speech, candidate translations, reverse translations, definitions and examples. Synonyms and antonyms appear as chips. Click a term to copy it. If the source provides a phonetic transcription, it appears next to the word; the speaker button reads it aloud.

When a provider does not answer, CyberWords still shows the parts it received and names the sources that failed, grouped into one line per service. A card that has definitions but no translation says **No translation** and names the services that did reply.

## Translate into another language

Open **Settings**, then **Languages**, and set **Translate into**. The choice applies to new lookups; words already in the history keep the language they were looked up in.

## Listen to a word

Click the speaker button in the result card. CyberWords tries Google Translate TTS first and falls back to Windows system voices when the network is not available. See [Pronunciation](Pronunciation) for why WebView2 speech synthesis is not used.

## Keep and revisit words

1. Open **History** from the panel.
2. Filter the list or search it by word.
3. Use **Save word** on an entry you want to keep. Saved words survive a history trim or a full clear.
4. Change how many entries are kept in **Settings → Data**.

See [History & Cache](History-and-Cache) for the local files and retention rules.

## Look up by clicking

In **Settings → Capture** you can enable **Look up on click**: hold Alt (the default), Ctrl or Shift and click a word. This is opt-in because the app consumes that click, so the application underneath never receives it. If you select Ctrl, Ctrl+Click stops opening links in new tabs. Unmodified clicks and drags are left alone. See [Keyboard Shortcuts](Keyboard-Shortcuts).

## Day-to-day caveats

- An application running as Administrator cannot be read unless CyberWords also runs elevated. It does not do that by default.
- MyMemory allows 5,000 anonymous characters per day. That is plenty for words and short phrases, not for paragraphs.
- The Google Translate endpoint is unofficial. It is labelled as such in Settings and can be turned off; MyMemory then handles translation alone.

For the full list of options, continue with [Settings](Settings).
