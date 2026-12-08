**English** · [Español](Pronunciation-es)

# Pronunciation

Click the speaker button on a result to hear the word without leaving the panel.

## How audio is chosen

1. **Google Translate TTS** is tried first, while the Google source is on. It uses the same keyless endpoint as the web translator and returns a real MP3 in the accent of the target language, which is what a learner normally wants.
2. **Windows system voices** are used when there is no network or the endpoint refuses the request, so pronunciation still works offline.

The audio request carries the word being pronounced. No identifier of your own is added.

## Why WebView2 speech synthesis is not used

WebView2's `speechSynthesis` speaks an utterance twice on Windows once a voice is assigned. Using it produced duplicated audio, so CyberWords asks the translation endpoint for a recording and only falls back to the system voices when necessary.

## If you hear nothing

- Check that audio is not muted and that a Windows voice is installed.
- Switch the target language in **Settings → Languages**: the accent follows that language.
- Turn the Google source off in **Settings → Sources** if the unofficial endpoint keeps failing: pronunciation then uses the installed Windows voice and no longer calls that endpoint.

See [Dictionary Card](Dictionary-Card) for the rest of the result and [Settings](Settings) for the language options.
