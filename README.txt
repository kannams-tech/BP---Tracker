MY BP TRACKER — INSTALLABLE WEB APP

Important:
A local HTML file opened from Downloads cannot be installed as a proper Chrome PWA.
This package must first be hosted at an HTTPS address. The app stores readings in the
browser on that device; it does not sync to another phone. Keep regular backups.

Files:
- index.html: tracker app
- manifest.webmanifest: app name, icon and display settings
- service-worker.js: offline caching
- icon-192.png and icon-512.png: home-screen icons

After hosting all files together at an HTTPS URL:
1. Open that HTTPS URL in Chrome on the OnePlus.
2. Tap Chrome's three-dot menu.
3. Choose "Install app" or "Add to Home screen".
4. Confirm. The app should appear in the app drawer/home screen.

Do not open index.html directly from Downloads for installation; use the hosted HTTPS URL.
