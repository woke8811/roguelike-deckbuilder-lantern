# roguelike-deckbuilder-lantern

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/woke8811/roguelike-deckbuilder-lantern/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/woke8811/roguelike-deckbuilder-lantern/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

**Lanternfall — The Sunken Stair**: an original roguelike deckbuilder that runs offline in a desktop browser. Built for make.fun's "Best Roguelike Deckbuilder Game" bounty.

Descend eight floors of branching rooms — combat, elites, rests, a shop, events, and the Drowned Bellkeeper boss — with a deck you build card by card. Every enemy telegraphs its intent (attack, multi-hit, block, buff) before it acts, so each turn is a plan: spend 3 energy from a fanned hand, stack Block, exploit Vulnerable, apply Weak, chain draw and 0-cost sparks, and pick your reward (or skip it to stay lean). Relics bend the rules; death ends the run, and no two descents draw the same road.

## Play

Open `game/index.html` in a browser — no build, no network. Click a card (or press `1`–`9`), then click a glowing enemy; `E`/`Enter` ends the turn, `Esc` cancels, `R` restarts after a run ends. Demo states: `#combat`, `#map`, `#reward`, `#boss`.

## Structure

- `game/index.html` — the whole game: card catalogue, foes, map, combat, rewards, rendering (inline SVG art, no external assets).
- `main.ts` — copies `game/` and `screenshots/` to `/output` and writes the judge's `dossier.json` via `vendor/makefun-game.ts` (from the make.fun kit, unchanged).
- `screenshots/` — real browser renders: combat cover, map, card reward, boss.

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts   # local dossier build (Node 22+)
node serve.ts                              # serve locally on :8080
```
