**English** · [Español](Dictionary-Card-es)

# Dictionary Card

Every lookup produces one compact card in the panel. Which fields appear depends on what the source returned.

## Fields

| Field | Meaning |
|---|---|
| **Word and part of speech** | The captured or typed term and its grammatical category when available |
| **Phonetic transcription** | Shown when the source provides one |
| **Translation** | Candidate translations into the language selected in Settings |
| **Reverse translation** | How the source language is translated back, useful when learning |
| **Definitions** | English definitions from Free Dictionary API, other languages from Wiktionary REST |
| **Examples** | Example sentences when the source includes them |
| **Synonyms and antonyms** | From Datamuse, shown as clickable chips |
| **Sources** | Names the services that supplied the answer |

With **Copy a term when clicking it** enabled (the default), clicking any term copies it to the clipboard; turn that setting off to make a click start a new lookup.

## Provider notices

If one service fails or has nothing for a word, the other results are still displayed and a notice names the providers that did not answer. Problems from the same service are grouped into one line, with the full text on hover.

A word with no definitions can still show a translation. The reverse case also has its own notice: when the translator did not answer but definitions did, the card says **No translation** and points at the services that did reply. A lookup in the same language never asks for a translation, so it never shows that notice.

## Sources

| Purpose | Service | Notes |
|---|---|---|
| Translation and word cards | Google Translate (`client=gtx`) | Unofficial and undocumented. Richest card. Can be disabled. |
| Translation fallback | MyMemory | 5,000 characters/day anonymously, 50,000 with an email |
| English definitions | Free Dictionary API | `dictionaryapi.dev`; always on |
| Other definitions | Wiktionary REST | Content is CC BY-SA and attributed in the panel |
| Synonyms and antonyms | Datamuse | English |

Google Translate, MyMemory, Datamuse and Wiktionary have switches in **Settings → Sources**; Free Dictionary API stays on for English definitions. Nothing is requested from a disabled source. Only the word you looked up is sent, and only to the service that answers it; see [PRIVACY.md](https://github.com/CyberGems/CyberWords/blob/master/PRIVACY.md).

## Keeping a result

Use the pin button to keep the panel open, **Save word** in History to keep the entry beyond a clear, and the speaker button to hear it. See [History & Cache](History-and-Cache) and [Pronunciation](Pronunciation).
