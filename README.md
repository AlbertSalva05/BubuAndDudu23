# Month 23 · A snow globe for Lala — v1.0.0

Static site, no build step. Monthsary No. 23 (Nov 29, 2026).

## Deploy on Netlify
- **Drag and drop:** open app.netlify.com → Sites → drag this folder onto the drop zone.
- **Git:** push this folder to a repo → New site from Git → publish directory `.`, no build command.
- **CLI:** `npx netlify-cli deploy --prod --dir .`

## Files
- `index.html` — the page (needs `support.js` next to it)
- `support.js` — runtime
- `assets/stickers/` — 7 sticker images
- `assets/img_family_23.png` — family portrait
- `404.html`, `netlify.toml`, `robots.txt`

## Notes
- Google Fonts load from the web; everything else is local.
- Countdown targets Dec 29, 2026 (year two).
- Phone shake works on Android; iOS Safari blocks motion without a permission prompt, so tap/drag the globe there.
