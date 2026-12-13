# IC4 Ride Caller (PWA)

Installable, offline-capable version of the IC4 Ride Caller workout page.

## Files

- `index.html` : the whole app (markup, styles, script)
- `manifest.webmanifest` : app name, icons, standalone display
- `sw.js` : service worker, caches the app for offline use
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` : home screen icons

## Hosting

A PWA must be served over HTTPS (or from `localhost`). Opening `index.html` from the file system will run the app but will not install it.

### GitHub Pages

1. Create a repository, for example `ic4-ride-caller`, and add these files at the repository root.
2. Repository Settings > Pages > Build and deployment > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Open `https://<user>.github.io/ic4-ride-caller/` in Chrome on the phone.
4. Chrome menu > "Add to Home screen" > "Install".

### Local test

```
python3 -m http.server 8080
# then open http://localhost:8080/
```

## Updating

Edit `index.html`, then change `VERSION` in `sw.js` (for example to `ic4-ride-caller-v2`). The installed app picks up the new version the next time it is opened online.

## Settings to change in `index.html`

- FTP default: `ftp:240` in the `S` object (also editable on the setup screen).
- Dial to watts calibration: the `CAL` table (watts at 85 rpm per dial setting).
- Console speed model: `speedOf()` (km/h = 4.668 x watts^0.381).
