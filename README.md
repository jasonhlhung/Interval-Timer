# Interval Timer

A workout interval timer that runs in the browser and works offline once added to an iPhone Home Screen.

**Open the app:** https://jasonhlhung.github.io/Interval-Timer/

## Features

- Adjustable get ready, work, switch and rest times
- Exercises per round (sets) and number of rounds
- Full-screen colour for each phase
- Progress bar for the current interval, and total time left
- "Up next" panel (tap it to skip ahead)
- Back, pause, skip and stop controls
- Beeps for interval changes and the last three seconds
- Portrait and landscape layouts
- Settings saved on your device

## How a workout runs

1. **Get ready** countdown
2. **Work**, then **Switch**, for each exercise in the round
3. **Rest** between rounds (this replaces the switch after the last exercise)
4. Repeat until all rounds are done

Intervals up to 90 seconds count down in seconds. Longer ones show minutes:seconds.

## Install on iPhone

1. Open the app link in Safari.
2. Tap **Share**, then **Add to Home Screen**.
3. Open it from the new icon once while online. After that it should work offline.

Turn off rotation lock to use landscape. If you hear no beeps, check that your phone isn't on silent.

## Hosting

GitHub Pages: **Settings → Pages → Deploy from a branch → `main`, `/ (root)`**.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: layout, styles and timer logic |
| `sw.js` | Caches the app for offline use |
| `manifest.json` | App name, icons and display settings |
| `icon-180.png`, `icon-512.png` | Home Screen icons |

## Updating

After changing any file, increase the version number in `sw.js` (for example `v10` to `v11`), or installed copies will keep showing the old version. Then open the app online, close it fully and reopen it.
