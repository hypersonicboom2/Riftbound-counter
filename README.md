# Flesh and Blood Counter

A simple two-player life counter for Flesh and Blood. Open `index.html` in a browser (works well on a phone).

- Tap −5 / −1 / +1 / +5 to change life; Player 1's half is rotated so it faces the opposite side of the table
- Starting life presets: Blitz 20, Young 30, Classic Constructed 40
- Random first-player picker (the winner gets a "1st" badge)
- Turn counter and undo
- State is saved in the browser between visits

## On mobile

It's an installable web app (PWA): no frameworks, about 6 KB of code plus icons, and it works offline after the first load.
Host the files over HTTPS (e.g. GitHub Pages), open the URL on your phone, then
**Add to Home Screen** (iOS Safari: Share → Add to Home Screen; Android Chrome: menu → Install app).
The screen stays awake while it's open (where the browser supports it).
