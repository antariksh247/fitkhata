# FitKhata

Offline-first PWA for daily food, body and workout tracking. Data is stored only on the device (IndexedDB); nothing is sent to GitHub or any server.

- `index.html` – app (UI + IndexedDB storage)
- `manifest.json` – install metadata (name, icons, standalone)
- `sw.js` – service worker (offline cache, stale-while-revalidate)

To ship an update: commit changes and bump `CACHE` in `sw.js`.
