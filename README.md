# Mind Map

A free, hand-drawn mind-map maker (Buzan style): paint branches with the Apple Pencil, 12 brushes, fill, lasso, shapes, a picture library in English and Amharic, radial layouts, and a Matrix and Focus timer for getting things done.
It is one file, `index.html`, so it runs anywhere.

## Files
| File | What it does |
|---|---|
| `index.html` | The whole app |
| `manifest.json` | App name, colours and full-screen start |
| `sw.js` | Works offline and keeps fonts on the device |
| `icon-*.png` | App icon (Home Screen, browser tab) |
| `README.md` | This page |

## Put it online with GitHub Pages
1. Make a new public repository on github.com, for example `mindmap`.
2. Upload **all the files in this folder** ("Add file → Upload files"), then "Commit changes".
3. Open Settings → Pages. Under "Build and deployment", choose "Deploy from a branch",
   branch `main`, folder `/ (root)`, and Save.
4. After a minute your app is at `https://<your-username>.github.io/mindmap/`.

## Use it on iPad or iPhone like an app
Open the link in Safari → Share → "Add to Home Screen". It gets the Mind Map icon, opens full screen, and works without internet after the first visit.

## Good to know
- Outside Claude, your maps are saved in the browser on that device only.
  Use "Save to your device" in My files to keep a backup file.
- Photos are stored inside the map, shrunk to save space.
- Voice typing and cloud sync work only in the Claude version.
