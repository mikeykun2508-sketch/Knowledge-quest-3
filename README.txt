# Knowledge Quest — Mobile PWA Demo

## Included
- Mobile-first dark UI
- 7 Main Domains × 7 demo tasks = 49 daily tasks
- Checkbox completion, XP and rank display
- Activity streak tracking when a full day is completed
- Local screenshot proof records
- Calendar, study time entry, backup export/import
- Basic offline caching through service worker

## Important limitations
- Topics are demo content, not the user's complete verified syllabus/notes.
- Screenshot upload currently stores a proof record locally; it does not upload to a server or verify topic content with AI.
- Data is stored in the browser on this device. It does not sync between phone and laptop.
- Daily missed-day rank penalties, authenticated cloud sync, AI proof verification, full quiz/exam engine, and complete curriculum are not yet implemented.
- Installable PWA requires HTTPS hosting (for example, GitHub Pages). Opening index.html directly may not allow installation/offline mode.

## Use on Android
1. Extract the ZIP.
2. Host the folder on an HTTPS static host such as GitHub Pages.
3. Open the hosted site in Chrome.
4. Chrome menu → Install app / Add to Home screen.
