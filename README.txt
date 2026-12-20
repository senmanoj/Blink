BLINK v0.0.1 — 74-Stage PWA Bundle (Offline Local Save, No Sign-In)
===================================================================

Included Files:
- index.html             (Complete 74-stage game + Daily Run + LocalStorage auto-save)
- manifest.json          (PWABuilder & Google Play TWA compliant web manifest)
- sw.js                  (Offline-first Service Worker)
- icon-192.png           (192x192 app icon)
- icon-512.png           (512x512 app icon)
- icon-maskable-512.png  (512x512 Android adaptive maskable icon)

Quick Steps to Package for Google Play Using Only Your Android Phone:
1. Extract this zip on your phone.
2. Create a public GitHub repository (e.g., blink-game) and upload all 6 files above to the root of the main branch.
3. In GitHub Repository Settings -> Pages, deploy from the "main" branch (/root).
4. Open https://www.pwabuilder.com in Chrome, paste your GitHub Pages URL, and tap Start.
5. Tap "Package For Stores" -> Android (Google Play):
   - Set Package ID (e.g., com.yourname.blink)
   - Set Version Name: 0.0.1  |  Version Code: 1
   - Download the zip (contains your .aab file, .keystore file, and assetlinks.json).
   - IMPORTANT: Back up your .keystore file and passwords safely to Google Drive!
6. Upload the generated assetlinks.json to .well-known/assetlinks.json in your GitHub repo (and later add your Play Console App Signing SHA-256 fingerprint so the browser bar stays hidden).
7. Upload the .aab file to Google Play Console -> Closed Testing.
