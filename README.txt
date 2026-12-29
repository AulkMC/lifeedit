LIFEEDIT APP PACKAGE

CONTENTS
- index.html: the Lifeedit app
- manifest.webmanifest: installable app metadata
- sw.js: service worker for app-shell caching
- icon.svg: Lifeedit flower app icon (same mark as the website)

QUICK START
1. Open index.html to run Lifeedit directly in a modern browser.
2. To install it as a proper home-screen app, publish the contents of this folder to a static HTTPS host (for example, Netlify).
3. Open the HTTPS URL in Chrome/Edge and choose Install, or on iPhone open the URL in Safari, tap Share, then Add to Home Screen.

The app stores personal preferences and workspace data in the browser on the device. Export a backup from Settings before clearing browser data or moving to another device.

NOTE
PWA installation and service workers require HTTPS (or localhost). Directly opening the HTML file works as a browser app, but cannot provide full PWA installation/offline behavior.
