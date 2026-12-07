# Privacy Policy — Canlı Dublaj (Live Dubbing)

_Last updated: 8 December 2026_

Canlı Dublaj (Live Dubbing) is a Chrome extension that dubs videos on tabii.com, YouTube and Netflix into the language you choose. It reads the video's subtitles, translates them and speaks them with a voice engine that runs on your own computer.

## What we collect
**Nothing.** We do not run any server, we have no user accounts, and we do not collect, store, sell or share any personal data. We do not use analytics or advertising trackers.

## What happens on your computer
- **Subtitles of the video you are watching** are read by the extension so they can be translated and spoken.
- **The voice engine** (installed separately with the setup file) runs only on your computer, at the address `127.0.0.1`. Subtitles, translations and audio sent to it never leave your computer.
- **Local translation model (optional):** if you choose to install it, translation also happens entirely on your computer.
- **Settings** (target language, volume, on/off) are stored with Chrome's own storage. Translated subtitles are cached on your computer so a video does not have to be translated twice.
- The voice engine keeps a small log file on your computer for troubleshooting. It is never sent anywhere.

## Online translation (only if the local model is not installed)
If you did not install the local translation model, the subtitle lines of the video you are watching are sent to Google Translate (`translate.googleapis.com`) to be translated. Only the subtitle text is sent — no account information, browsing history or personal data. Google's privacy policy applies to that request: https://policies.google.com/privacy

## Audio
To tell male and female speakers apart, the voice engine can listen to Chrome's audio on your computer. This audio is analysed in memory and is not recorded, stored or sent anywhere.

## Removal
Remove the extension from Chrome, and run `Kaldir.bat` (Uninstall) in the setup folder to remove the voice engine and all its files.

## Contact
circassian1977@gmail.com
