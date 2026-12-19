# Flowback Logbook

Offline well-test logger for phones. Open the site in Safari on an iPhone, tap Share, then Add to Home Screen. It then runs like an app and works with no signal. Readings are saved on each phone only; use Options > Back up data to move them.

Files: `index.html` (the whole app), `sw.js` (offline cache: bump `VERSION` on every change), `manifest.webmanifest` and icons.

## Releasing an update
1. Bump `APP_VERSION`/`APP_CODE` in `index.html` and `VERSION` in `sw.js`.
2. Copy the new signed `FlowbackLogbook.apk` here and update `version.json` (same version and code).
3. Push. Phones pick it up from Options > Check for updates.
