# Lift Log: workout tracker (installable web app)

Plain HTML/JS, no build step, no server code. Data is stored on the phone (browser localStorage) and never leaves it.

## Features
- Log workouts: exercises, sets, weight, reps. Tick ✓ on each completed set.
- Pre-fills each exercise from your last session; "Repeat last workout" button.
- 28 built-in exercises plus your own (type a new name in the picker).
- History by month; tap a workout to view, change date, edit or delete.
- Progress per exercise: estimated 1RM (Epley), top weight, volume, total reps over time,
  with trend line, % change and 3M/6M/1Y/All ranges.
- Personal records: best e1RM, heaviest set, best session volume, best weight at each rep count.
  PRs are flagged live while you lift.
- Weekly training volume chart (last 12 weeks).
- Backup: export JSON (restore later), export CSV for Excel. lb/kg label.
- Works offline once installed (service worker).

## Try it on your PC
    cd workout-tracker
    python -m http.server 8000
Open http://localhost:8000 (use the browser's phone view to see the mobile layout).

## Put it on your phone
Installing needs HTTPS, so host the folder somewhere free:
- **GitHub Pages:** new repo, upload these files, Settings > Pages > Deploy from branch `main` / root.
  Your URL is https://<username>.github.io/<repo>/
- **Netlify Drop:** drag the folder onto https://app.netlify.com/drop

Then on the phone open the URL and:
- **iPhone (Safari):** Share > Add to Home Screen
- **Android (Chrome):** menu ⋮ > Install app / Add to Home screen

## Backups
Data lives only in that phone's browser. Use Settings > Export backup now and then and keep
the file (e.g. in Google Drive). Uninstalling the app or clearing site data erases it.

## Updating the app
Upload new files to the host; the app picks them up next time it opens online
(bump `CACHE` in sw.js to force a refresh).
