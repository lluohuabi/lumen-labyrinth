# Lumen Labyrinth

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/lluohuabi/lumen-labyrinth/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/lluohuabi/lumen-labyrinth/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

A tiny maze adventure about carrying a lantern through living darkness,
where your light keeps you alive and also paints a target on you. One
self-contained HTML file, no build step, no network requests: open
`game/index.html` in a desktop browser and play, or serve it locally with
`node serve.ts` and open http://localhost:8080.

## How to play

- Move with **WASD / arrow keys** (touch swipe and on-screen keys also work).
- Find the **golden key**, then reach the **moon gate** it unlocks.
- Collect stars for score; chain pickups quickly to raise your combo
  multiplier (up to x9). Finish fast for an S/A/B/C rank and a
  PERFECT CLEAR bonus.
- The HUD counts your time, steps, stars, key, hearts and lantern fuel.

## The systems

- **Living darkness** — your lantern burns fuel and its light circle shrinks
  and flickers as fuel runs low; the warm centre cools to blue at the edge.
  Fireflies refill fuel, stars push the dark back. If the lantern dies you
  lose a heart and relight at the entrance. The key, moon gate, portals and
  fireflies shine as small pulsing beacons through the dark, so the maze is
  navigable by light, not by memorising a fully lit map.
- **Light vs. safety** — from level 2 a hunter ghost pathfinds toward you
  (breadth-first search), and its detection radius grows with your lantern's
  brightness: a brighter light shows you more maze and draws the hunter.
  Patrol wisps and spike traps cost hearts on contact.
- **Portals** — paired cyan/magenta vortexes placed in dead ends, chosen by
  true BFS corridor distance so they are a real shortcut and never block the
  only route.
- **Procedural levels** — mazes are generated per level (recursive
  backtracker plus carved loops), growing from 15x11 up to 31x21, always
  fully connected. Best time/score per level is kept in local storage.
- **Presentation** — canvas rendering with glowing connected walls, crystals,
  runes, fireflies, particles and hand-drawn icons (no emoji, no image
  assets); all sound effects are synthesised with WebAudio.

## Repository layout

- `game/index.html` — the whole game (HTML/CSS/JS, offline).
- `main.ts` — Node 22 entry that hands the game in: copies `game/` and
  `screenshots/` to `/output` and writes `dossier.json` via
  `vendor/makefun-game.ts` (the make.fun kit library, copied unchanged).
- `screenshots/` — real browser renders of the game; first by name is cover.
- `serve.ts` — tiny static server for local play.

## License

MIT — see `LICENSE`.
