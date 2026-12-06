# ShiftGoal app

Everything the app needs is in `www/`. It has no external dependencies: Chart.js and the fonts are bundled, so it works offline.

```
www/                  the app (open index.html, or host this folder)
  index.html
  manifest.webmanifest   makes it installable
  sw.js                  makes it work offline
  vendor/  fonts/  icons/
assets/icon-only.png   1024px icon, used to generate the native app icons
capacitor.config.json  settings for building Android / iOS apps
```

## Option A: install it as an app (fastest, no stores)

1. Put the contents of `www/` on any HTTPS host. Free options: GitHub Pages, Netlify, Cloudflare Pages, Vercel. Dragging the `www` folder into Netlify Drop is the quickest.
2. Open the address on the device and install:
   - **Android (Chrome):** use the **Install** button in the app header, or menu, then Install app.
   - **iPhone / iPad (Safari):** Share, then Add to Home Screen.
   - **Windows / Mac / Chromebook (Chrome or Edge):** use the **Install** button in the app header, or the install icon in the address bar. It opens in its own window like a normal desktop app.

To try it on your own computer first:

```
cd www
python3 -m http.server 8080
```

then open http://localhost:8080. `localhost` counts as secure, so install and offline mode work there. Opening `index.html` straight from disk also runs the app, but it can't be installed that way.

**Updating:** after you change any file in `www/`, bump `CACHE` in `www/sw.js` (for example `shiftgoal-v2`) so installed copies pick up the change.

## Option B: real Android / iOS apps (for the Play Store and App Store)

This wraps the same `www/` folder in a native shell using [Capacitor](https://capacitorjs.com).

You need Node.js, plus:
- **Android:** Android Studio.
- **iOS:** a Mac with Xcode.

```
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android @capacitor/ios
npx cap add android
npx cap add ios            # Mac only
npm install -D @capacitor/assets
npx capacitor-assets generate    # makes app icons from assets/icon-only.png
npx cap sync
npx cap open android       # builds and runs from Android Studio
npx cap open ios           # builds and runs from Xcode
```

After editing anything in `www/`, run `npx cap sync` again.

Publishing needs a developer account with each store: Google Play (one-time fee) and Apple Developer Program (yearly fee). Check the current prices on their sites.

## Option C: a Windows / Mac installer (.exe / .dmg)

The installed-app route in Option A already gives a desktop window. If you need a traditional installer file, [Tauri](https://tauri.app) or [Electron](https://www.electronjs.org) can use `www/` as the front end without changes.

## Good to know

- Data is stored on the device, in the app's own storage. There is no account and no sync, so a phone and a laptop each have their own copy. Clearing the browser or app data erases it.
- If the date changes while the app is open in the background, it recalculates when you come back to it.
