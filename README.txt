GUG CLOUD9 — ATTENDANCE MANAGER

Files:
- index.html: app
- manifest.webmanifest: installable PWA settings
- sw.js: offline cache
- icon-192.png / icon-512.png: app icons

DEPLOY TO GITHUB PAGES
1. Extract this ZIP.
2. Upload all five files (and this README) from the attendance_manager_pwa folder to the root of your GitHub repository.
3. Commit changes and wait for GitHub Pages to publish.
4. Open the published website in Chrome on Android.
5. Use Chrome menu > Add to Home screen / Install app.

DATA SAFETY
- Attendance is stored locally in this browser on this device.
- This build keeps the existing storage key used by the previous Class Attendance Manager Pro, so its subjects, students and records should remain available.
- It also attempts a one-time import from the GUG Cloud9 v4 storage format if that is present and the previous app storage is not present.
- Do not clear Chrome/site storage or uninstall/clear app data before exporting a JSON backup.
- Download a backup regularly and keep it somewhere safe.

PDF REPORTS
Generate the report and tap its Save PDF button. The browser print dialog opens; choose Save as PDF (on Android, select Save as PDF in the print destination list).

The app works offline after the first successful load and service-worker caching.
