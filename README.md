# ORYA SCANNER PRO — AO Security
*Understand Before You Open.* — Developer: Abdulbayes ORYA

Online-first link-safety scanner. Dari / Pashto / English. Links are **never opened or executed**.

## Structure
- `docs/` — frontend PWA (static; served by GitHub Pages and used by Capacitor)
- `backend/` — Node.js + Express + SQLite API (SSRF guard, rate limit, VirusTotal, Google Safe Browsing, DNS, redirect chain)
- `capacitor.config.json`, `package.json` — Android packaging

## Backend
```
cd backend && npm install
cp .env.example .env      # add VIRUSTOTAL_API_KEY / GOOGLE_SAFE_BROWSING_KEY, set ALLOWED_ORIGIN
npm start                 # http://localhost:3000/api/health
```
Deploy to Render, Railway or Fly.io (Node >= 18, persistent disk for `DB_PATH`). Keys live only in server env vars.
Third-party lookups run only when the user ticks the consent box in Settings.

## Frontend (GitHub Pages)
Repo Settings → Pages → Branch `main`, folder `/docs`. Open the site → Settings → enter your backend URL (HTTPS).

## Android APK
```
npm install
npx cap add android
npx cap sync android
```
Add to `android/app/src/main/AndroidManifest.xml` inside `<manifest>`:
`<uses-permission android:name="android.permission.INTERNET"/>` and `<uses-permission android:name="android.permission.CAMERA"/>`.
Then `npx cap open android` → Build → Build APK(s) (Android Studio, JDK 17). Replace launcher icons via Android Studio → Image Asset using `docs/icon-512.png`.

## Upload checklist (final)
`docs/` -> index.html, manifest.json, sw.js, icon-192.png, icon-512.png (all five in the SAME folder; logo and banner are already inside index.html)
`backend/` -> server.js, package.json (from backend-package.json), .env.example (from env.example)
root -> package.json (from root-package.json), capacitor.config.json, render.yaml, README.md, LICENSE, .gitignore (from gitignore.txt)
`assets/` -> icon-only.png, splash.png
`.github/workflows/` -> build-apk.yml
Settings -> Pages -> Branch main, folder /docs. Then open the site in Chrome: Offline Tools shows an install checklist.

## Permanent Android app (APK, UI inside the app)
1. Upload the whole project to GitHub (keep `.github/workflows/build-apk.yml`, `assets/`, `capacitor.config.json`, `package.json`, `docs/`).
2. GitHub -> Actions -> "Build Android APK" -> Run workflow. After ~5-8 minutes open the run and download **ORYA-SCANNER-PRO-apk** (zip containing `app-debug.apk`).
3. Install the APK on the phone (allow "Install unknown apps" for your file manager). The whole interface is stored inside the app, so it opens with no internet, forever. Only the link checks use the internet.

## Connect the backend (VirusTotal, Safe Browsing, redirects)
1. Free keys: VirusTotal (virustotal.com -> profile -> API key) and Google Safe Browsing (Google Cloud Console -> enable "Safe Browsing API" -> API key).
2. render.com -> New -> Blueprint -> pick this repo (uses `render.yaml`). Paste both keys when asked. Copy the service URL (https://xxxx.onrender.com).
3. In the app: Settings -> Backend URL -> paste -> Save -> **Test connection**. To bake it into every install, put the URL in `<meta name="orya-api" content="https://xxxx.onrender.com">` in `docs/index.html`.
Free Render services sleep after ~15 minutes idle; the first scan after that can take up to a minute.

## Install on Android from Chrome
1. Publish `docs/` with GitHub Pages (HTTPS is required for install).
2. Open the site link in **Chrome for Android**, wait a few seconds.
3. Tap the **Install app** button inside ORYA (Dashboard top), or Chrome menu (⋮) → **Install app** / **Add to Home screen**.
4. Open it from the home screen: it runs full screen without the browser bar and works offline.
If the option does not appear: use Chrome (not an in-app browser), reload once so the service worker registers, and check `manifest.json` and both icons load (no 404).

## Online verification (no backend needed)
Every scan runs live checks from the browser and lists which ones ran, failed or were skipped: Google Public DNS (existence, IPs, name servers), Cloudflare security DNS (domains already blocked as malware/phishing), RDAP (domain age). Only the domain name is sent, never the full link; can be disabled in Settings. VirusTotal, Google Safe Browsing and redirect chains need the backend. No scanner can guarantee a link is 100% safe; reports never count a failed source as safe.

## Risk scoring
Sum of weighted indicators (capped at 100). Levels: 0-19 low, 20-39 moderate, 40-59 suspicious, 60-79 high, 80-100 critical. A confirmed provider detection is shown as critical. No findings never means safe.

## Status
All 26 required pages plus 6 extra tools (Message Scanner, Bulk Scan, Password Checker, Text Encoder, Security Tips, Backup & Restore). Online pages (Domain Inspector DNS, Redirect Analyzer, Threat Intelligence, Link Reputation) need the backend URL in Settings.
Themes: Black & Blue Ice, Black & Green, Black & Red, Black & Violet. Fonts: 4 English + 4 Dari/Pashto (Google Fonts, system fallback offline).
QR scanning uses the browser BarcodeDetector API (Chrome/Android); other browsers show an unsupported message.
Not yet: PDF export, TLS certificate and WHOIS data.

(c) 2026 AO Security. MIT License. Results are indicators, not guarantees.
