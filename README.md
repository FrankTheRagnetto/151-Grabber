# 151 Grabber

Paste a link, get every image on the page saved in order: 001.jpg, 002.png, … in a folder named as you like. Desktop (Linux, Windows) and Android.

Part of The 151 Universe family of apps.

## Download

Version 0.7.6, from the [latest release](https://github.com/FrankTheRagnetto/151-Grabber/releases/latest):

- **Android**: [151-grabber-0.7.6.apk](https://github.com/FrankTheRagnetto/151-Grabber/releases/latest/download/151-grabber-0.7.6.apk)
- **Linux**: [151-grabber-0.7.6-linux.tar.gz](https://github.com/FrankTheRagnetto/151-Grabber/releases/latest/download/151-grabber-0.7.6-linux.tar.gz) – unpack it, install the Python parts once (`pip install PyQt6 requests beautifulsoup4 pillow`, Python 3.10+) and run `./run.sh`.
- **Windows x64**: [151-grabber-windows-x64.zip](https://github.com/FrankTheRagnetto/151-Grabber/releases/latest/download/151-grabber-windows-x64.zip) – unpack it anywhere and double-click `151 Grabber.bat`. Nothing to install: Python and every library are inside.

**Android** – download the APK on the phone, open it and allow your browser to install apps when Android asks. If you already have a copy of this app that you built yourself, uninstall it first: Android does not update an app signed with a different key. Release APKs are signed with the certificate SHA-256 `BA:F6:6C:75:55:C0:EE:8A:72:ED:FF:86:93:2B:78:A5:97:37:A5:8E:F8:B0:FE:D2:27:D2:D9:D6:8C:64:8F:B1` (`apksigner verify --print-certs <file>.apk`).

Every release lists the SHA-256 of its files in its notes.

<img src="docs/screenshots/grabber-phone.png" alt="On a clean phone" width="360">

*On a clean phone.*

## Known limits

- The Windows build has not been started on a real Windows PC yet. If it does not open, run `151 Grabber (debug).bat` and please open an issue.

## What it does
- Reads the page and saves its images in the order the page shows them, at the best size the page offers.
- Follows the "next" arrow on sites that show one image per page, staying in the same chapter.
- "Pages it links to": lists the pages a page links to, guesses which ones belong together (chapters, episodes), lets you untick the ones you don't want, and saves each one in its own folder.
- Joins image strips that a site splits in two.
- Android: downloads keep going in the background with a progress notification; several jobs at once.

## What it does not do
No video, no pages behind a login, no pages that load images only while scrolling. No accounts, no tracking.

**Use it only on content you have the right to download.**

## Run
Desktop: Python 3.10+, `pip install PyQt6 requests beautifulsoup4 pillow`, then `./run.sh`.

Android: JDK 21 and the Android SDK, then `cd android && ./gradlew assembleDebug`. Signing is optional: put `keystore.properties` and your keystore in `android/.signing/` (ignored by git); without it debug uses the Android debug key and release is unsigned.

## Tests
- `python3 autotest.py` – the desktop core against a local fake website.
- `cd android && ./gradlew testDebugUnitTest` – the Android core on the JVM.

All test pages and images are synthetic. Code comments are in Italian.

## License
MIT (see `LICENSE`). jsoup, requests, Beautiful Soup, Pillow and PyQt6 keep their own licenses.

The Windows zip bundles PyQt6 (GPL-3.0) and Qt (LGPL-3.0), so that zip as a whole is distributed under GPL-3.0; the app's own code stays MIT. The license texts are inside the zip; PyQt6 and Qt sources: https://riverbankcomputing.com/software/pyqt/ and https://download.qt.io/.

A personal project, shared as is: no support, but issues are welcome.
