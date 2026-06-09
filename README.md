# Gigabox — Homepage Redesign (production build)

Static, self-contained build ready for **GitHub Pages**. No build step required.

## What's inside
- `index.html` — the page (case-study rail + live clickable prototype)
- `*.jsx` / `data.js` — app source, transpiled in-browser via Babel standalone
- `ui.jsx` — shared UI incl. `StorePhoto` (renders baked images)
- `gb-images.js` — store photos baked in as data URIs
- `styles.css` — visual system
- `.nojekyll` — tells GitHub Pages to serve files as-is (no Jekyll processing)

## Removed for production
- ❌ `image-slot.js` (editor web component)
- ❌ `.image-slots.state.json` (runtime-fetched state sidecar)
- ❌ `window.omelette` / preview-runtime writes
- ❌ all browser-side state-file dependencies

Images are now baked into `gb-images.js` and rendered with plain `<img>` tags — nothing is fetched at runtime except the React/Babel CDN libraries.

## Deploy to GitHub Pages
1. Create a repo and push the **contents** of this folder to the root (or a `/docs` folder).
2. Repo → **Settings → Pages** → Source: *Deploy from a branch* → pick your branch and folder.
3. Open the published URL.

## Run locally
Open `index.html` directly, or serve the folder:
```
python3 -m http.server 8000
```
then visit http://localhost:8000

## Note
React, ReactDOM and Babel load from the unpkg CDN, and JSX is compiled in the
browser. For a heavier-traffic production site you'd precompile the JSX and
self-host the libraries, but this build runs as-is on GitHub Pages.
