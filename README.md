# 30-Day Toilet Try Adventure

A playful 30-day potty-training calendar (Dec 14, 2026 – Jan 12, 2027) that runs as a single, self-contained web page: `index.html`.

## What it does

- **Adventure trail:** 30 stepping-stone days. Today glows, and future days stay locked (🔒 Soon) until they arrive.
- **Each day:** tap to stamp a ✓, which counts as 1 try; − / + changes it between 1, 2 and 3+. The 💩 button is separate.
- **Celebrations:** stamp and pop animations, cheer pop-ups, confetti and synthesized sounds (Sound On/Off toggle, plus a Cheer! test button).
- **Progress:** Days Marked, In a Row, Best Streak and total 💩, with a progress bar.
- **Sticker book:** 10 Dragon Friends cards, one unlocked for every 3 days in a row (3, 6, 9 … 30). Locked cards show as a blurred mystery; tap any card to open it full size. Card images live in `cards/`.
- **Grand Prize:** one prize, typed into the page, revealed when all 30 days are marked.
- **Saves automatically** in the browser (`localStorage`): the name (edit it in the header), prize, sound setting and all progress. Reset asks a grown-up multiplication question first.

## Hosting on GitHub Pages

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. Open `https://<your-username>.github.io/30-day-calendar/` on the phone and use **Add to Home Screen** (Safari: Share → Add to Home Screen; Chrome: ⋮ → Add to Home screen / Install app).

The home-screen icon comes from `apple-touch-icon.png` (iPhone/iPad) and `manifest.webmanifest` with `icon-192.png` / `icon-512.png` (Android). Keep these files next to `index.html`.

Progress is stored on each device separately. Apart from the icon files and Google Fonts, everything is built into `index.html`, so it keeps working offline once loaded (with system fonts when offline).
