# Nausea Log — iPhone home-screen app

This is a small Progressive Web App (PWA). It stores entries in the browser on the device and does not send them to a server.

## Put it on your iPhone

1. Upload the contents of this folder to a static HTTPS host. The simplest route is GitHub Pages (the site files can be public, but the symptom entries are not uploaded there; they stay in Safari on your phone).
2. Open the resulting HTTPS website in **Safari** on your iPhone.
3. Tap **Share** → **Add to Home Screen** → **Add**.
4. Open it from the new Home Screen icon. After the first successful load, the app shell can work offline.

## Data and privacy

- Entries are stored in Safari's local browser storage on this device.
- No account, analytics, or server upload is configured.
- Export CSV for a spreadsheet/doctor appointment, or JSON for a restorable backup.
- Importing a JSON backup appends entries; check for duplicates if importing more than once.
- Export backups regularly. Clearing Safari website data, deleting the website data, or changing browsers/devices can remove access to locally stored entries.
- The app is not encrypted separately from the device/browser. Use a device passcode and avoid sharing the phone while it is unlocked.
- This is a tracking aid, not a diagnostic tool. Selected triggers are observations, not proof of cause.

## Updating

When you change files and redeploy, update the cache version in `sw.js` (the `nausea-log-v1` string) so installed copies fetch the new app shell.
