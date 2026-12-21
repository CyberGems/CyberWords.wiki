**English** · [Español](Updates-es)

# Updates

CyberWords is 0.x, so every release is published as a **pre-release**. GitHub's `releases/latest` endpoint ignores pre-releases and answers 404 for them; use the [release list](https://github.com/CyberGems/CyberWords/releases) instead.

## Automatic check

**Settings → About → Check for updates automatically** is on by default. A few seconds after startup the app checks the published manifest. It only reads the version and notes: nothing is downloaded until you ask. A new version changes the tray entry from **Check for updates…** to **Update to vX.Y.Z**.

The check can be turned off at any time, and **Check for updates** runs it on demand.

## The update notice

When an update is available, the notice shows:

- the installed and available versions side by side;
- the release highlights;
- **Download update**, **Later**, **Skip this version** and **Release page**.

**Later** closes the notice without skipping the version, so it will be offered again. **Skip this version** hides that specific version until a newer one is published. **Release page** opens the release in your browser.

During a download the button becomes **Downloading** with a progress bar and a cancel action. Once the download completes, **Install and restart** appears; the app restarts on its own after installation. If a check fails, the notice says so and offers **Check again** instead of claiming you are up to date.

## Signatures

Installers are signed with minisign and the public key is compiled into the app. The manifest carries a signature for both `windows-x86_64` and `windows-x86_64-nsis`, so an update detected through either path is verified before installation. `SHA256SUMS.txt` in the release lets you check the downloaded file independently.

## Portable edition

Portable builds do not check for or install updates in the app. Download the new ZIP from the [release list](https://github.com/CyberGems/CyberWords/releases) and unpack it over your folder. Keep your `data` directory: it holds your settings, history and cache. See [Installation & Setup](Installation-and-Setup).

## Before a stable release

Alpha and 0.x builds may change data formats. Keep a copy of your profile folder before upgrading if you rely on saved words.
