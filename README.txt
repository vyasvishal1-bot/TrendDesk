TRENDDESK — free installable web app

LOCAL TEST (Windows / VS Code)
1. Extract the ZIP, open the trenddesk-pwa folder in VS Code.
2. Open Terminal > New Terminal. Run: python -m http.server 8000
   If python is not recognized, try: py -m http.server 8000
3. Open http://localhost:8000 in Chrome or Edge. Keep the terminal running.
   Alternatively use the VS Code Live Server extension.

FREE HOSTING AND MOBILE INSTALL
4. Create a public GitHub repository named trenddesk. Upload the contents of the extracted folder (including icons/), not the ZIP itself. Do not upload personal backups or media.
5. In Settings > Pages, choose Deploy from a branch, main, / (root), Save.
6. Open the published HTTPS URL on your phone. Android: Chrome menu > Add to home screen > Install (wording may vary). iPhone: Safari Share > Add to Home Screen; enable Open as Web App if offered.

FEATURES
Discover: category-specific sites, X accounts, searches, source management.
Saved links: links or standalone notes, edit notes, category filters, CSV export, JSON backup and restore.
Media: import local files with permission to reuse; stored in IndexedDB. Download or delete each file.
Planner: titles, dates, notes, and Researching / Editing / Ready / Published status.
Offline: after the app loads successfully online, the app shell and local data work offline. External sites require internet and may require logins or subscriptions.

LIMITATIONS
The app has no server, API fees, automated live news feed, direct social-media downloader, AI features or automatic cloud sync. Links, notes and planner can be transferred via JSON backup/restore. Media are NOT included in the JSON backup; download them separately. Browser storage can be cleared or evicted, so keep backups and originals. GitHub hosts the public app code, not your saved research. Free hosting is subject to provider limits. No native APK or App Store release.
