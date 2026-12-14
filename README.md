# Mind Map — editable sketchbook build

A canvas-first, hand-drawn mind-map PWA. This build keeps the original app's identity and existing workflows while adding incremental editing and creative tools.

## Files
- `index.html` — complete app
- `manifest.json` — installable PWA metadata
- `sw.js` — offline app/font caching and update handling
- `icon-*.png` — app icons
- `IMPLEMENTATION_NOTES.md` — implementation details, compatibility notes, and QA status
- `RESEARCH_AND_IMPLEMENTATION_ROADMAP.md` — evidence summary and prioritized recommendations

## Run locally
Serve this folder over HTTP (rather than opening `index.html` directly), for example:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/`. For public deployment, upload every file in this folder to the same directory on a static host such as GitHub Pages. The service worker registers on localhost and GitHub Pages hosts.

## Install
Open the hosted URL in a supported browser and use its install / Add to Home Screen command. After the first successful load, the service worker caches the core app files for offline use.

## Save and backup
Maps are stored locally in the browser on that device. Use the app's **Save to your device** option in My files to create a portable backup. Keep regular backups before major edits or browser/device changes.

## Main additions in this build
- Editable Bézier branch shaping with two independent control handles, retaining legacy bend compatibility.
- Optional rich-text node editing.
- Editable WordArt and reusable vector doodles.
- Illustrated poster look and additional illustrated example.
- Compact sketchbook-style creative controls, with existing paint tools retained.

See `IMPLEMENTATION_NOTES.md` for what has been checked and what still requires real-device testing. See `RESEARCH_AND_IMPLEMENTATION_ROADMAP.md` for evidence-informed product priorities.
