# Org Chart Builder

An offline-capable web app for building organizational charts, with profiles (phones, vehicles,
addresses, warrants, cases, criminal history, attachments), shared-record detection, timeline,
filters, spreadsheet import, and multiple organizations.

**No data is stored in this repository or sent to any server.** Everything a user enters stays in
their own browser on their own device (optionally encrypted with an app password). This repository
only holds the app's code.

## Use it
- Open the GitHub Pages address for this repository.
- **PC (Edge/Chrome):** click **Install app** in the top bar, or use the install icon in the address bar.
- **iPhone (Safari):** Share → **Add to Home Screen**.

## Files
- `index.html` – the whole app
- `sw.js` – offline support (caches the app's own files only)
- `manifest.webmanifest`, `icons/` – install settings and app icon
