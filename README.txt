Habit Flame — Install Guide
============================

This folder contains (all files at the same level, no subfolders):
- index.html    (the app itself)
- manifest.json (app name, icons, standalone-mode settings)
- sw.js         (service worker, lets it run offline)
- icon-192.png, icon-512.png, icon-180.png, icon-167.png, icon-152.png, favicon-32.png (home screen icons)

When uploading to GitHub, just select all these files together and upload them
to the root of the repo — no folder to create, so there's no risk of the
browser silently dropping a dragged folder.

Two ways to install this on your iPhone:

Option 1 (easiest, no hosting needed):
1. Get the whole zip onto your iPhone (AirDrop, email, or the Files app).
2. Unzip it inside the Files app.
3. Tap index.html and choose "Open in Safari."
4. Tap the Share button, then "Add to Home Screen."
5. A "Habit Flame" icon will appear on your home screen — tapping it opens
   the app full-screen, with no browser bar, just like a native app.

Option 2 (best, with full offline support):
The service worker needs the files served from a real web address to work
reliably — opening the file directly (file://) may not fully support it.
A free way to host it:
1. Go to https://app.netlify.com/drop on a computer.
2. Drag the whole habit-flame-app-en folder onto the page.
3. You'll get a link (like something.netlify.app) — open that in Safari
   on your iPhone.
4. Tap Share, then "Add to Home Screen."

Either way, the app will sit on your home screen just like any other app.

Where's the data stored?
-------------------------
All your habits and streaks are saved locally in your phone's browser
storage (localStorage). If you delete the app or clear browser data,
this information will be lost — so treat it carefully.

How it works
-------------
- Adding a new habit starts its counter (day/hour/minute/second) right away
- Tap "Mark today done" once each day
- If you miss a full day, the next time you open the app it automatically
  resets the streak — your previous best is saved under "Best streak"
