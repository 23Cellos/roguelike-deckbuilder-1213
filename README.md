[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/23Cellos/roguelike-deckbuilder-1213/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/23Cellos/roguelike-deckbuilder-1213/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

# Ember Spiral — a roguelike deckbuilder

Climb a 15-floor branching spire of ash and embers, build a deck around fire, and relight the Dawn Beacon before Veyra, the Beacon Eater, finishes the dark. Ember Spiral is one self-contained `index.html` (122 KB): no build step, no downloads, no external assets — it plays fully offline in any desktop browser with mouse, keyboard, or both.

## The idea

You are the Warden of the Beacon. Every run is a fresh climb: a branching map of battles, elites, events, shops and rest sites leads up three acts — the Ember Foothills, the Ashen Archive and the Dawn Crucible — to Veyra's boss fight at the top. Combat is turn-based card play against foes who announce their next move, so each turn is a small puzzle: spend your 3 Energy, block the hit that is coming, and set up the turn after. Between fights you choose 1 of 3 new cards (or skip for gold), hunt elites for relics, thin your deck at shops, and forge permanent upgrades at rest sites — so no two climbs are built the same way.

The signature twist is **Ember Brand**: branded foes take double Burn damage, and when a branded foe dies its Burn bursts onto every other foe. Sequencing — brand, ignite, then finish the branded foe at the right moment — is the heart of a Burn deck, and it is taught from your very first hand.

## How to run it

**Just play (nothing to install):** open `index.html` in a desktop browser and press **Begin the Climb**. That is the whole game.

**Play through a local server (optional, needs Node.js 22.18+):**

```sh
node serve.ts
```

This serves the `game/` folder and prints an address such as `http://localhost:8080` — open it in Chrome or any desktop browser. Use `--port <n>` to choose another port.

**Build the make.fun entry (needs Node.js 22.18+):**

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` into `out/` and writes `out/dossier.json` using the vendored `vendor/makefun-game.ts`. Running it twice produces byte-identical output.

Notes: the browser build needs no Node, no internet and no assets. Sound starts after your first click or keypress (browser autoplay rules) and can be muted with `M`. Your best floor is remembered in `localStorage` when available; the game still works if storage is blocked.

## How to play

- **Map:** click a glowing room — Battle, Elite, Event, Shop or Rest. Gold means reachable now; white is where you stand. The boss waits at floor 15, with a guaranteed Rest on floor 14.
- **Combat:** click a card, then click a foe. You have 3 Energy per turn and draw 5 cards. Read the pill above each foe — `ATK 9`, `ATK 4×2`, `BLOCK 8`, `CHARGING 20` (it hits *next* turn) — then press **End Turn** when ready. Unspent cards are discarded; Block expires at the start of your next turn.
- **Build:** after each battle take 1 of 3 cards or skip for 10 gold. Elites always drop a relic. Shops sell cards, relics and potions plus one card removal — a thinner deck of good cards beats a fat deck of maybes. Rest sites heal 30% of max HP *or* forge an upgrade (★). Events gamble gold, health, relics and curses.
- **Win or fall:** defeat Veyra to relight the Beacon and win the run; hit 0 HP and the Ash claims you. Either way, start a new climb with a fresh seed.

| Input | Action |
|---|---|
| Mouse | Click cards, foes, rooms, potions and buttons |
| `1`–`9` | Select / play a card in hand |
| `←` `→` (or `Tab`) | Choose a target foe |
| `Enter` | Confirm target / start a run |
| `E` | End turn |
| `D` | View your deck |
| `H` | Help (full rules and status glossary) |
| `M` | Sound on/off |
| `Esc` | Cancel selection / close panels |

## What's inside

- Branching three-act map (15 floors) with guaranteed rest before the boss
- Turn-based combat: Energy, Block, draw/discard/exhaust piles, Powers, and statuses — Vulnerable, Weak, Strength, Dexterity, Burn and Ember Brand
- 29 playable cards plus 1 curse, 12 relics, 3 boss relics, 5 potions, 5 events, 12 foe types (including 3 elites and a three-phase boss)
- Floating damage numbers, combat log, hit shakes, card-cast animation and synthesised sound — all generated in code, no image or audio files
- Mouse and full keyboard play; best-floor record saved locally; deterministic screenshot scenes via `?shot=combat`, `?shot=map`, `?shot=reward` or `?shot=boss`

## Files

| Path | What it is |
|---|---|
| `index.html` | The complete game. This is the file to open and play. |
| `game/index.html` | Byte-identical copy used by the make.fun entry layout. |
| `main.ts` | Entry builder: copies `game/` + `screenshots/` to the output dir and writes `dossier.json`. |
| `serve.ts` | Tiny local static server for `game/` (development convenience). |
| `vendor/makefun-game.ts` | make.fun's vendored dossier library, unchanged from the kit. |
| `screenshots/` | 4 real browser renders: combat (cover), map, elite reward, boss. |
| `shots.json` | Screenshot scene list used to capture those renders. |
| `STRATEGY.md` | Design rationale, how the entry meets the brief, critique/revisions and verification. |
| `LICENSE` | MIT licence. |

MIT licensed. All names, art, numbers and text are original to this entry.
