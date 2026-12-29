# Darbhanga Disaster Death Monitor — Offline PWA

## Included
- Installable Progressive Web App shell with manifest and service worker.
- Offline app-shell caching after the first successful HTTPS visit.
- Local case database using browser IndexedDB (no cloud/server database).
- Darbhanga's 18 blocks and disaster categories.
- Add, edit, delete and search records.
- Dashboard KPIs, year/block/disaster/payment filters.
- Block-wise and disaster-wise summaries.
- PDF via browser Print → Save as PDF.
- Excel-compatible `.xls` export, CSV export.
- JSON backup and restore.

## Important: hosting is required once
A PWA service worker requires a secure HTTPS origin (localhost is allowed for development). Opening `index.html` directly from a file manager will NOT enable PWA installation or offline service-worker support.

To use it:
1. Upload the contents of this folder to a static HTTPS host such as GitHub Pages, Netlify, or another approved HTTPS hosting service.
2. Open the HTTPS address in Chrome while online.
3. Wait for the app to load fully once; this installs the offline cache.
4. In Chrome menu, choose **Install app** or **Add to Home screen**.
5. Open the installed app once. After that, the cached app shell and locally entered data work offline.

## Exports
- PDF: Reports → Generate PDF → choose “Save as PDF” in the print dialog.
- Excel: Reports → Export Excel. The `.xls` file is an Excel-compatible HTML workbook, not a modern zipped `.xlsx` file.
- JSON backup: Reports → Download JSON Backup. Store a copy in a safe folder.

## Data safety
Records are stored in IndexedDB under the browser's site storage for this exact HTTPS origin and Chrome profile. Clearing Chrome site data, uninstalling/resetting the browser, or changing the hosting domain can make existing local records inaccessible. Export JSON backups regularly. The app does not upload records.

## Production limitations to address before official deployment
- No PIN / login protection yet.
- JSON restore replaces existing records after confirmation; always back up first.
- No native SQLite database: PWA uses IndexedDB as its browser-local database.
- PDF uses browser print-to-PDF; add a vetted embedded Devanagari font for official Hindi PDF output.
- Excel export is `.xls`-compatible, not `.xlsx`.
- This starter is not security-audited for sensitive government personal data. Use only in accordance with department data-security policy.
