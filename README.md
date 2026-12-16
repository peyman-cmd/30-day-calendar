# 30-Day Toilet Try Adventure

A playful 30-day potty-training calendar (Dec 14, 2026 – Jan 12, 2027) that runs as a single, self-contained web page: `index.html`.

## What it does

- **Adventure trail:** 30 stepping-stone days. Today glows, and future days stay locked (🔒 Soon) until they arrive.
- **Each day:** tap to stamp a ✓ for trying, toggle a 💩 for days he pooped, and count toilet sits with − / +.
- **Celebrations:** stamp and pop animations, cheer pop-ups, confetti and synthesized sounds (Sound On/Off toggle, plus a Cheer! test button).
- **Progress:** Days Marked, In a Row, Best Streak, total 💩 and total 🚽 sits, with a progress bar.
- **Sticker book:** a collectible hero card unlocks at 5, 10, 15, 20 and 25 days in a row. Tap a card to open it full size.
- **Grand Prize:** one prize, typed into the page, revealed when all 30 days are marked.
- **Saves automatically** in the browser (`localStorage`): the name (edit it in the header), prize, sound setting and all progress. Reset asks for confirmation first.

## Hosting on GitHub Pages

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. Open `https://<your-username>.github.io/30-day-calendar/` on the phone and use **Add to Home Screen**.

Progress is stored on each device separately. Everything except the Google Fonts is built into the file, so it keeps working offline once loaded (with system fonts when offline).
