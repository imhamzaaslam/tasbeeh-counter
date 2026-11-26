# Tasbeeh Counter

A mobile-first, offline tasbeeh counter built with Alpine.js 3, Tailwind and Lucide icons. No backend and no build step.

## Run
Open `index.html`, or serve the folder over HTTPS or localhost (needed for install, offline mode and keep-awake):

    python3 -m http.server 8000

## Features
- LCD-style counter with a large tap button, undo and reset
- Light vibration on every tap (`TAP_VIBRATION_MS` in `index.html`), with an on/off setting
- Multiple counters with Arabic text and targets, auto-advance, themes, dark mode
- Stats, JSON export and import, installable PWA that works offline
