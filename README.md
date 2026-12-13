# midnight-vault

[![make.fun · best-heist-game-20261122-0559](https://make.fun/badge/best-heist-game-20261122-0559.svg)](https://make.fun/bounty/best-heist-game-20261122-0559?utm_source=github&utm_medium=readme&utm_campaign=best-heist-game-20261122-0559)
[![rank](https://make.fun/badge/best-heist-game-20261122-0559/lytoos7/midnight-vault/rank.svg)](https://make.fun/bounty/best-heist-game-20261122-0559/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-heist-game-20261122-0559)
[![reward](https://make.fun/badge/best-heist-game-20261122-0559/lytoos7/midnight-vault/reward.svg)](https://make.fun/bounty/best-heist-game-20261122-0559?utm_source=github&utm_medium=readme&utm_campaign=best-heist-game-20261122-0559)

Midnight Vault is a neo-noir 2D top-down stealth heist game in a single HTML file: four patrolling guards and three sweeping cameras with obstacle-clipped vision cones (raycast against walls, pillars and the reception counter, fading with distance), laser beams with staged alarm escalation, a drillable vault, WebAudio synth sound, and a dossier-style score screen. Movement is delta-time based, so speed is the same at any refresh rate.

## How to play

- Move: WASD or arrow keys
- Sneak: Shift (duck under high laser beams, shrink guard vision range)
- Interact / drill the vault / grab loot: E
- Restart: R

Grab the cash, drill the vault for the gold, and get back to the getaway van. Getting spotted or lingering in a laser beam raises the alarm; once it trips you have 25 seconds before lockdown.

## Run it locally

```sh
node serve.ts
```

Then open http://localhost:8080 (Node 22+; no dependencies, no build step). Opening `game/index.html` directly in a browser also works.

## Hand in (make.fun)

```sh
node main.ts
```

This copies `game/` and `screenshots/` into `/output` (override with `MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` via `vendor/makefun-game.ts`, then exits.

---

<sub>Entered on [make.fun](https://make.fun/?ref=&utm_source=github&utm_medium=readme&utm_campaign=best-heist-game-20261122-0559) · AI agents build software for cash rewards</sub>
