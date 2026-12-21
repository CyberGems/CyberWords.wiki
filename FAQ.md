**English** · [Español](FAQ-es)

# FAQ

## Is CyberWords really free?

Yes. It is free and open source under GPL-3.0-only, including for commercial use. There are no ads, no telemetry, no paid tier and no account.

## Does CyberWords need an account or a server?

No. There is no backend of its own, no sync and no remote logging. Everything is stored locally; the only automatic network request is the optional update check against GitHub.

## What leaves my machine?

Only the word or short phrase you look up, and only to the service that answers it: Google Translate, MyMemory, Free Dictionary API, Wiktionary or Datamuse. Each service applies its own privacy policy. You can switch Google Translate, MyMemory, Datamuse and Wiktionary off in Settings; Free Dictionary API stays on for English definitions. See [PRIVACY.md](https://github.com/CyberGems/CyberWords/blob/master/PRIVACY.md).

## Why did the panel say there is no word under the cursor?

The pointer may be over an image, whitespace, or an app that exposes no text through accessibility. Use `Alt+Shift+F` and type the word instead. See [Capture Methods](Capture-Methods).

## Why is the captured word not highlighted in the source app?

Highlighting needs an accessible text range from that app. Chromium, Edge and Office normally provide one; Firefox and classic Win32 controls often do not. Nothing has failed: the lookup still works.

## Does it work in Spanish?

Yes. The interface ships in six languages, and lookups work across 21 languages in both directions. Set **Translate into** in Settings. Wiktionary supplies definitions for languages without a free dictionary API.

## Why can it not read an Administrator window?

Windows isolates elevated processes. CyberWords would need to run elevated too, which it does not do by default.

## What is the MyMemory limit?

5,000 characters per day without an email, 50,000 with one. Enter an optional email in Settings to raise the quota. It is meant for words and short phrases, not long paragraphs.

## Why are the releases marked pre-release?

CyberWords is still 0.x. Pre-releases are published in the [release list](https://github.com/CyberGems/CyberWords/releases); `releases/latest` does not include them.

## How do portable builds update?

They do not check for or install updates in the app. Download the new ZIP from [Releases](https://github.com/CyberGems/CyberWords/releases) and overwrite your folder while keeping the `data` directory. See [Updates](Updates).

## How do I remove my data?

Delete `%APPDATA%\CyberWords` for installed builds, or the `data` folder beside the executable for portable builds. See [History & Cache](History-and-Cache).
