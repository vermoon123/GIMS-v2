# GIMS — Ground Improvement Management System (v3)

Static web app (plain HTML/CSS/JS, no build step) on Firebase Authentication +
Cloud Firestore. Light and dark themes, mobile-first, analytics dashboards.

## Files (keep them together in the repo root, no sub-folders)
| File | What it is |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest`, `sw.js` | Install-as-app support (network-first, so deploys are never stale) |
| `logo-192.png`, `logo-512.png` | App icons / favicon |

## Deploy: GitHub -> Vercel
Replace the files in your repo with these (same names) and commit. Vercel redeploys
automatically. First time: Framework Preset = **Other**, leave build settings empty.
Add your Vercel domain in Firebase -> Authentication -> Settings -> Authorized domains.
Firestore rules are unchanged.

## How the dashboard numbers are calculated
An *activity* is one Ground Improvement slot for one section on one date.

* Every recorded session counts: completed (incl. late), ongoing, missed.
* Today's and future slots from **active** schedules with no session yet count as
  **upcoming** - or **missed** once the grace period has passed with no session started
  (the same rule the app already used).
* Past days only count recorded sessions. The app has no record of what *should* have
  happened before a schedule existed, so it never invents misses.
* Cancelled sessions are not counted. Completion rate = completed / (completed + missed).
* All dates are computed in Philippine time (`TZ = 'Asia/Manila'`), not UTC and not the
  device's clock.
* Admin and OIC dashboards use the same functions; the OIC's are limited to their own sections.

Charts are small inline SVG/CSS components (no library, no CDN) so the project stays a
single deployable file, follows the light/dark theme through CSS variables, and works
offline. Chart colours: `--ch-*` variables at the top of the stylesheet.

## Theme
Follows the device's dark-mode setting; the sun/moon button overrides it and is remembered.
