# GIMS — Ground Improvement Management System (v2)

Static web app (plain HTML/CSS/JS, no build step) backed by Firebase
Authentication + Cloud Firestore. Light and dark themes, mobile-first.

## Files (keep them all in the same folder, no sub-folders)

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | Lets phones "Install" the app |
| `sw.js` | Service worker (needed for the install prompt) |
| `logo-192.png`, `logo-512.png` | App icons / favicon |

`index.html` still works on its own; the other files only add
install-as-app support and the favicon.

## Deploy: GitHub -> Vercel
1. Create a GitHub repo and upload **all 5 files** to the repo root.
2. Vercel -> *Add New Project* -> import the repo.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty. Deploy.
4. Every later `git push` / GitHub web edit redeploys automatically.

## One-time Firebase setup for the new domain
Firebase Console -> Authentication -> Settings -> **Authorized domains** ->
add your Vercel domain (e.g. `your-app.vercel.app`). Without this, sign-in
fails with `auth/unauthorized-domain`.

Firestore rules are unchanged from the previous version (users, sections,
schedules, sessions, studentIds).

## Theme
Follows the device's dark-mode setting by default; the sun/moon button in
the top bar overrides it and is remembered per device.
