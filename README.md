# Moonlit Harbor Kart Cup

[![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/competitions/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=badge&utm_campaign=makefun)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/ikun52521-max/moonlit-harbor-kart-cup/rank.svg)](https://make.fun/competitions/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=badge&utm_campaign=makefun)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/ikun52521-max/moonlit-harbor-kart-cup/reward.svg)](https://make.fun/competitions/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=badge&utm_campaign=makefun)

An entry for the [Make the best kart racer game](https://make.fun/competitions/best-kart-racer-game-20261222-1600) bounty on [make.fun](https://make.fun).

Race seven rival karts over three laps of a lantern-lit harbor circuit at night. The track winds past houses, pine trees, glowing paper lanterns and a boat-filled bay. Item crates grant a **Boost Star**, a **Bubble Shield**, or a **Melon Rind** to drop behind you. Drift through corners to keep your speed, watch the live standings and minimap, and cross the checkered finish first to take the cup.

## Play

Open `game/index.html` in a desktop browser — it plays offline, no build step and no network requests. Or serve the folder with any static server.

- **Arrows / WASD** — drive
- **SHIFT** — drift
- **SPACE** — use item
- **P** — pause · **R** — restart · **ENTER** — start / race again

## What's inside

- `game/index.html` — the whole game: Catmull-Rom harbor circuit, kart physics with off-track slowdown, rubber-banding AI rivals, item system, lap/position tracking, minimap, synth sound effects, and staged screenshot scenes (`?shot=start|play|end`).
- `main.ts` — Node 22 entry program that copies `game/` and `screenshots/` to the output directory and writes `dossier.json`.
- `screenshots/` — real renders of the game's own code: the starting grid countdown, mid-race boosting on lap 2, and the finish standings.
- `vendor/makefun-game.ts` — the make.fun game library, copied from the competition kit unchanged.

MIT licensed.
