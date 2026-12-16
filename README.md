# Mirror Market — Spot the Difference
[![make.fun bounty](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/pikaqiupikaqiupikaqiu-cell/mirror-market/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/pikaqiupikaqiupikaqiu-cell/mirror-market/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)

A complete, original spot-the-difference game built for make.fun's
"Make the best spot the difference game" bounty
(`best-spot-the-difference-game-20261216-0400`).

Two paintings of the same night market hang side by side — but a forger
changed a few details in the copy. Find every difference before the
lanterns go out.

## How to play

Open `game/index.html` in a desktop browser. It works fully offline,
including from `file://` — no server, no network requests, no external
assets. All art is drawn procedurally on `<canvas>`; all sound is
synthesised with WebAudio.

- **Click** either painting where the two differ. Found differences get
  a green ring on both paintings, and the HUD counts how many remain.
- **6 levels** (Lantern Lane → Festival Finale), 5–10 differences each,
  with shrinking time limits.
- Differences are recolours, removals, resizes and reshapes of houses,
  trees, lanterns, stalls, boats, flowers, cats, stars, clouds and the moon.
- **Scoring:** 100 points per find, +20 per combo step, +5 per second
  left when a level is cleared. A wrong click costs 5 seconds.
- **Hints:** 3 per level (button or `H`), −50 points each; a dashed ring
  pulses around one unfound difference.
- **Pause** with the button or `P`; restart a level any time; sound toggle included.

## Repository layout

- `game/index.html` — the whole game (single file, inline CSS/JS).
- `main.ts` — Node 22 entry point: copies `game/` and `screenshots/` to
  `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` via the
  vendored make.fun library.
- `vendor/makefun-game.ts` — make.fun's library, copied unchanged from the kit.
- `screenshots/` — 3 screenshots of the game running in Chrome
  (start card, mid-level with found markers, finale card).
  Regenerate with `game/index.html?shot=start|play|end`.

## Run the hand-in locally

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Requires Node.js 22.18 or later.

## Licence

MIT — see `LICENSE`.
