# Oscar Sales Manager upgrade

Files: index.html, manifest.json, service-worker.js, icon-192.png, icon-512.png.

## Android / GitHub Pages installation
1. Create a GitHub repository and upload all five files at the repository root.
2. Open repository Settings → Pages. Select deploy from branch, `main`, folder `/ (root)`, save.
3. Wait for the HTTPS Pages URL to publish. Open it in Chrome on the Redmi phone while online once.
4. Visit the app URL; allow it to load completely. Chrome menu ⋮ → Install app (or Add to Home screen).
5. Open installed Oscar Sales Manager. Turn off Wi-Fi/mobile data and test.

PWA service worker installation requires a secure origin (HTTPS; GitHub Pages provides HTTPS) or localhost. Opening index.html directly as a file will still run the app and use browser storage, but will not register the service worker or install as a full PWA.

## Storage / migration / backup
The app first reads IndexedDB. On first upgrade, if IndexedDB has no saved dataset, it imports the legacy `localStorage` key `oscarSalesManager_v1` and writes the dataset to IndexedDB. Keep using the same browser profile on the same device. Use Export backup periodically. Restore replaces records after confirmation.

## Features
- Dashboard calculator with +, −, ×, ÷, decimals, Clear, backspace and equals.
- Cart checkout supports several catalog products, quantity, price, bill totals and Cash/Transfer/POS/Credit payment.
- Catalog stock is checked at checkout and decremented, never below zero; alerts show at 2 or below. Restock control adds units.
- Existing expense, product, sales records, profit, backup restore, CSV export preserved.

## Important testing notes
This source is provided, but installation/device QA cannot be physically performed from this workspace. Test using a copy of your existing backup before relying on the app for live records. Legacy records are migrated, not erased.
