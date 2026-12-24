# Emberfall Vale

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

A complete little open world in one self-contained HTML file. The beacon above
Emberfall Vale has gone dark on festival eve: cross the meadows, gather five
ember shards, ride Mira's cart along the east road over Willow Ford, climb the
beacon hill, and light it again before nightfall.

## The world

- **Millbrook Village** — bakery, cottages, chimney smoke, and Mira, who starts your errand
- **The Old Mill** — a turning windmill west of the village
- **Willow Ford** — where the cart road crosses the river
- **Pinewood Shrine** and the **Standing Stones** — quiet landmarks in the north
- **Sunfield Farm** — wheat fields and Fern, who knows the road
- **Harbor of Reeds** — docks, sailboats, and Sella waiting for the light
- **Emberfall Beacon** — the striped lighthouse on the hill, with Keeper Wren

Six villagers to talk to, a five-step quest chain with a dotted route to your
next objective, a live minimap (press **M** for the full parchment map), a
rideable horse cart, stamina, drifting cloud shadows, birds, and a day that
slowly turns to dusk — lamps come on as the light fades.

## Controls

| Key | Action |
|---|---|
| WASD / arrows | Walk |
| Shift | Run (uses breath) |
| E | Talk / gather ember shards / light the beacon |
| F | Ride or leave the cart |
| M | Fold / unfold the map |
| Mouse click | Walk there |

## Run it

```sh
node serve.ts        # then open http://localhost:8080
```

Or open `game/index.html` directly in a desktop browser — the game is a single
static file with no libraries and no network requests, and plays fully offline.

## Entry program

`main.ts` (Node 22+) copies `game/` and `screenshots/` to `/output` and writes
`/output/dossier.json` with the vendored `vendor/makefun-game.ts`, as the kit
requires. Locally: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/Lee12345665432/emberfall-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/Lee12345665432/emberfall-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
