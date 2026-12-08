**English** · [Español](Capture-Methods-es)

# Capture Methods

Windows exposes text through several unrelated mechanisms. No single one covers every application, so CyberWords tries three routes in order and reports which one answered.

## 1. UI Automation TextPattern

Used by browsers, Office, WinUI, Electron and most Chromium-based apps. It returns the exact word together with its text range, which also lets CyberWords highlight the word in the source window. Typical capture time: 5 to 40 ms.

## 2. Classic Win32 edit controls

Windows edit controls answer `EM_CHARFROMPOS`. This covers Notepad, older dialogs and anything built directly on common controls. These controls expose no UI Automation text pattern at all, so this route is not optional. Typical capture time: 1 ms.

## 3. MSAA

Microsoft Active Accessibility is the last resort for legacy providers, through `accValue` and `accName`. It may return a whole field instead of a word, so CyberWords treats it as low confidence.

## When all three fail

The panel still opens with the search field and a short explanation, rather than appearing to do nothing. You can type the word and continue normally.

## Limits you will notice

- **Elevated applications:** Windows protects them from lower-integrity processes. CyberWords cannot read text from an app running as Administrator unless CyberWords is also elevated, which it does not do by default.
- **Terminals, games and canvas text:** they draw their own text and expose no accessibility tree.
- **Visual highlight:** it depends on the source app providing a selectable text range. Chromium and Edge work; Firefox often does not expose a range, and Win32 controls have none. No error is reported when there is no highlight.
- **Multi-monitor setups:** the panel is placed next to the pointer on the monitor that has the pointer, and flips when it would overflow that monitor's work area. Mixed scale factors are handled per monitor.

## Click to capture

Hold Ctrl, Alt or Shift and click a word to look it up. The gesture is off by default; once you enable it, **Alt** is the default modifier because Ctrl+Click and Shift+Click already mean something in browsers and editors. A click that triggers a lookup is consumed, so the application underneath does not receive it. With Ctrl selected, Ctrl+Click no longer opens a link in a new tab. Unmodified clicks are untouched, and a press-release pair that moved more than a few pixels is treated as a drag and ignored. The same result is always available through the global shortcut without any interference.

Configure the modifier and mouse button in **Settings → Capture**. See [Keyboard Shortcuts](Keyboard-Shortcuts).
