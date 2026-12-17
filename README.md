# Daily Duty Log

A private, offline-first, mobile-friendly duty journal.

## Included
- Daily duty entries with date, shift, hours, site and duty post.
- CCTV monitoring, alarm/incident, action-taken and shift-handover fields.
- Search, date filtering, edit and delete.
- Daily and monthly print-ready reports. Select **Save as PDF** in the browser print dialog. Daily document title and suggested filename include the selected date (for example, `Daily-Duty-Log-2026-12-17`).
- JSON backup/restore and CSV export.
- Installable web app manifest and service-worker offline cache.

## Privacy and storage
All duty records are stored in the current browser's localStorage. The app does not send entries to GitHub or any backend. The GitHub repository stores only the application source code. Browser data is specific to this device/browser; clearing site data, private browsing, or changing devices can make records unavailable. Export JSON backups regularly.

Avoid storing passwords, access codes, confidential CCTV footage, or unnecessary personal information.

## Run / deploy
Open `index.html` using a local web server for full service-worker/offline support. For hosting, enable GitHub Pages in **Settings → Pages** and choose the `main` branch with `/ (root)`, or configure GitHub Actions as the Pages source. Availability of Pages for a private repository depends on the GitHub plan and repository settings. After first online load, the service worker caches the app for offline use.
