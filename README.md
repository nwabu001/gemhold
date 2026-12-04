# Gemhold

▶ **Play on OpenGame (Game Jam #1 entry):** https://opengame.io/g/n9zqsamsa3  
▶ **Mirror:** https://gemhold.nsol-studio.workers.dev

**Match. Build. Conquer.** A match-3 kingdom-siege game that runs in the browser.

- Match gems to power 5 heroes with unique skills
- Make special gems and swap them together for mega-combos
- An endless campaign with 7 difficulty tiers, enemy abilities and adaptive Threat scaling
- A floating isometric kingdom with 8 buildings, real-time upgrades and offline production
- Rival raids with trophy leagues, a Royal Chest every 4 hours, and daily streaks
- A guided start, plus a full in-game guide (📖)

📖 **How to play:** see [USER_GUIDE.md](USER_GUIDE.md), or press 📖 in the game.

## Run it
It's a single file with no build step and no dependencies. You can either:
- open `index.html` in a modern browser, or
- serve the folder: `python -m http.server 8000`, then visit http://localhost:8000

## Deploy
The game is hosted on Cloudflare Workers as a static site at https://gemhold.nsol-studio.workers.dev. To update it, run this from a folder that contains only `index.html`:
```
wrangler deploy --assets . --name gemhold --compatibility-date 2026-11-01
```

## Rules compliance (OpenGame Game Jam #1)
Plays in a desktop browser. No sign-in, payments, crypto or ads. Gems are only earned by playing. All art is drawn in code and all audio is synthesized with Web Audio. Saves use `localStorage`.

© 2026 Gemhold. Made for OpenGame Game Jam #1.
