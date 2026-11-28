Pre-Market Planner PWA
======================
Files: index.html, manifest.webmanifest, sw.js, icons/  (keep them together in one folder)

Host over HTTPS (service workers + install need it):
  - GitHub Pages / Netlify Drop / Cloudflare Pages / Vercel: upload this folder as-is.
  - Local test: `python3 -m http.server 8000` then open http://localhost:8000

Install:
  - Android/Chrome: tap the Install button in the header (or menu > Install app).
  - iPhone/iPad: Safari > Share > Add to Home Screen.
  - Desktop Chrome/Edge: install icon in the address bar.

Notes:
  - Installed apps have their own storage: re-enter Alpaca keys once after installing.
  - Only the app shell works offline; Alpaca data always needs a connection.
  - When you change index.html, bump VERSION in sw.js (pmp-v1 -> pmp-v2) so phones pick up the update.
