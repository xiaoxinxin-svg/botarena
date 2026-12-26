[![make.fun · u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/xiaoxinxin-svg/botarena/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/xiaoxinxin-svg/botarena/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)

Contest:https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b
Bounty: https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b

# BotArena — Replayable Duel Arena

A zero-dependency, single-file arena where autonomous bots duel over 30 seeded delivery orders. Every order is played twice with seats swapped, so seat luck never decides the winner.

## Rules implemented
- 30 orders per leg, played twice with seats swapped (60 rounds total)
- Order size 1–5, ceiling 8–28, cost 3 per unit, capacity 24 per bot per leg
- Valid bid: `cost < bid ≤ ceiling`; lowest bid wins; ties go to Seat A
- Winner earns `bid − cost`; capacity is consumed by order size
- Deterministic: same seed, same orders, same match, every time

## Features
- 4 built-in strategies: Undercutter, Balanced, MarginMax, Adaptive
- Custom bot JSON import/export (`{"name":"Mine","margin":0.35,"sizeBias":0.05}`)
- Step-by-step replay with full bid reveal, capacity bars and per-leg earnings
- Auto-play replay
- Ladder across all bot pairings on the same seed
- Shareable seed links (`#seed=12345`)
- Downloadable replay JSON

## Run
Open `index.html` in any browser. No build step, no dependencies, works offline.

## Submission notes
- Entry: `index.html` (single file)
- Suggested screenshots: match result, replay round, ladder
- Bounty: Build BotArena: a replayable duel arena for autonomous bots

## Repository layout
- `game/index.html` — the complete game (single file, no build step, no network requests; open it in desktop Chrome, works offline)
- `main.ts` — Node 22+ standard-library-only bundler: run `node main.ts` to write `output/` containing `game/`, `screenshots/` and `dossier.json` (deterministic, byte-identical across runs)
- `screenshots/` — real screenshots of the running game
- `LICENSE` — MIT

## Build the submission bundle
```sh
node main.ts
```
