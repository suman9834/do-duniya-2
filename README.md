# Do Duniya 2 — Release v1 (PWA)

## What's included
- Browser game build in `index.html`
- PWA manifest and app icon
- Offline service worker cache
- Install prompt for compatible browsers
- Privacy/game-information disclosure

## Run locally
For service-worker testing, serve this folder from localhost:
- Python: `python -m http.server 8000`
- Open: `http://localhost:8000`

Opening `index.html` directly still runs the game, but PWA installation/offline caching requires HTTPS or localhost.

## Publish as a website
Upload the CONTENTS of this folder to a static host (for example GitHub Pages, Netlify, or Cloudflare Pages). Keep `index.html`, `manifest.webmanifest`, `sw.js`, and `icon.svg` together at the site root. Use HTTPS.

## Android
This is an installable web app (PWA), not a signed APK/AAB. Once the HTTPS website is live, it can be installed from a supported Android browser. A Play Store release requires a Trusted Web Activity/native wrapper, signing, store listing, privacy policy URL, and Play Console review.

## Monetization status
No ad SDK, payment flow, online account, or global leaderboard is connected. Do not add ads until the site is stable and the ad provider has approved the app/site. Never promise earnings; revenue depends on eligible traffic, geography, engagement, and policy compliance.

## Before public launch
1. Replace the support placeholder with a real monitored email.
2. Publish a full privacy policy and terms page appropriate to the countries served.
3. Test keyboard, touch, pause/resume, sound, local saves, and offline mode on real devices.
4. Add server-backed accounts/leaderboard only with secure backend rules and abuse protection.