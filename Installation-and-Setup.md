**English** · [Español](Installation-and-Setup-es)

# Installation & Setup

## System Requirements

| Requirement | Minimum |
|---|---|
| **Operating system** | Windows 10 or Windows 11, 64-bit |
| **Architecture** | x64 |
| **Processor** | Dual-core 1 GHz or equivalent |
| **Memory** | 2 GB |
| **Disk space** | ~100 MB |
| **Runtime** | WebView2 Evergreen Runtime (included by default in Windows 10 and 11) |
| **Privileges** | Standard user |

## Download

Get `CyberWords_{version}_x64-setup.exe` or the portable ZIP from the [release list](https://github.com/CyberGems/CyberWords/releases). CyberWords is 0.x, so all releases are marked as pre-release: GitHub's `releases/latest` endpoint does not resolve them, and the release list is the place to look. `SHA256SUMS.txt` in the same release carries the checksums of both files.

## Install

1. Run the downloaded setup.
2. Start CyberWords from the Start menu. It stays in the system tray and does not open a main window.
3. Press `Alt+Shift+D` over a word to check that capture works.
4. Open **Settings** to choose your languages and sources.

## Portable edition

Unpack the ZIP into any folder and run `CyberWords.exe`. The profile lives in a `data` folder beside the executable, so the app can travel on a USB stick. The portable build never changes Windows autostart and does not download updates by itself: use the **Release page** action in the update notice to fetch the new ZIP.

## Windows SmartScreen

The installer is not Authenticode-signed, so Windows may show the blue "Windows protected your PC" dialog on first run. This is expected for an unsigned executable. Click **More info** and then **Run anyway** to continue. You can verify the file first by comparing its SHA-256 with `SHA256SUMS.txt`, scanning it on VirusTotal, or building from source. The source code is public.

## First run

On the first launch, CyberWords opens a three-step welcome guide:

1. **Welcome**: choose the interface language, theme (CyberWords, Gray, Light or System) and accent tint
2. **Languages & Capture**: choose the source and target translation languages, review the default lookup and quick-search shortcuts, and optionally enable modifier + click lookup
3. **Ready**: quick tips for looking up the word under the cursor, opening quick search and using the tray icon

Use **Skip** or `Esc` to finish early. Every choice can be changed later in Settings. To reopen the guide, use **Show welcome guide** from the help menu in the main window or from **Settings → About**.

After the guide finishes, the tray pin tip opens in its own passive window without taking focus from the active app; tick **Don't show again** to skip it on later launches.

## Build from source

```powershell
git clone https://github.com/CyberGems/CyberWords.git
cd CyberWords
npm install
npm run tauri dev        # development with hot reload
npm run tauri build      # NSIS installer and updater artifacts
```

`npm run tauri build` signs the updater artifacts, so it needs the minisign key: put the contents of `~/.tauri/cyberwords.key` in `TAURI_SIGNING_PRIVATE_KEY`. Without it the build stops instead of producing an installer the updater would reject.

The checks used by the release workflow are:

| Command | Purpose |
|---|---|
| `npm run format:check` | Prettier formatting, tolerant of CRLF and LF |
| `npm run i18n:check` | Key parity across the six locales, plural families, dead keys and the generated Rust tray labels |
| `node scripts/smoke.mjs` | Fast invariants, no app needed |
| `cargo test --manifest-path src-tauri/Cargo.toml` | Rust unit tests |
| `cargo test --manifest-path src-tauri/Cargo.toml --test providers_live -- --ignored` | Live provider checks |

The live provider tests contact the real services and are ignored by default.

## Uninstall

Use Windows Settings or the installer's uninstaller. To remove your data too, delete the profile folder: `%APPDATA%\CyberWords` for installed builds, or the `data` folder next to the executable for portable builds. See [History & Cache](History-and-Cache).
