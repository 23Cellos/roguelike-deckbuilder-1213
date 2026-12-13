# Ember Spiral — Strategy

## The idea in one paragraph

Ember Spiral is an original roguelike deckbuilder about relighting a beacon. You play the Warden, climbing a 15-floor branching spire through three acts (Ember Foothills → Ashen Archive → Dawn Crucible) to face Veyra, the Beacon Eater. Each run you assemble a deck from 29 playable cards (plus one curse), collect relics and potions, and make routing choices on the map — because the floor you take determines the fights, shops, rests and risks you get. The game's signature mechanic, **Ember Brand**, gives it an identity distinct from generic deckbuilders: branded foes take double Burn damage, and when a branded foe dies its Burn bursts onto the others, rewarding the sequencing of *brand → ignite → finish*.

## How to run it

- **Play immediately:** open `index.html` in a desktop browser. No install, no network, no build step.
- **Serve locally (Node.js 22.18+):** `node serve.ts` serves `game/` on `http://localhost:8080` (add `--port <n>` for another port).
- **Build the make.fun entry (Node.js 22.18+):** `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` copies `game/` and `screenshots/` to `out/` and writes a deterministic `dossier.json` via the vendored library.
- **Deterministic screenshots:** append `?shot=combat`, `?shot=map`, `?shot=reward` or `?shot=boss` (plus `&seed=7`) to capture the four bundled scenes.

## How it meets the brief

| Brief requirement | Where it is met |
|---|---|
| Branching map that ends a run | 15-floor node map with typed rooms (Battle/Elite/Event/Shop/Rest/Boss), edges, reachable/current/done states and act banners; the run ends by beating Veyra on floor 15 or falling to 0 HP. Visible in screenshot 2. |
| Turn-based card combat, Energy/Block, draw/discard | 3 Energy per turn, draw 5, Block that expires at your turn start, inspectable Draw/Discard piles, deck viewer (`D`). Visible in the cover screenshot. |
| Enemy intents | Word-and-number pill above every foe (`ATK 9`, `ATK 4×2`, `BLOCK 8`, `CHARGING 28`, `+STR`, `SUMMON`), colour-coded by kind; charged attacks telegraph a full turn ahead. |
| Card rewards | After every battle: choose 1 of 3 cards (rarity-weighted) or skip for 10 gold. Screenshot 3. |
| Relics | 12 normal relics (elites always drop one; shops/events sell them) and 3 boss relics chosen after Veyra. Shown in the HUD and screenshot 3. |
| Rest/shop or events | Rest = heal 30% or forge an upgrade; Shop = cards/relics/potions/card removal; 5 multi-choice events with curses, gambles and heals. |
| Elite and boss | 3 elite guardians with relic drops; Veyra (185 HP) with a 28-damage charged Eclipse and Strength phases at 66%/33% HP. Screenshot 4. |
| Win/lose and restart | Victory screen after the boss relic, defeat screen at 0 HP, both with run statistics and a one-click new climb (fresh seed). |
| Mouse and keyboard | Click-to-play plus `1–9` cards, `←/→` targeting, `Enter` confirm, `E` end turn, `D` deck, `H` help, `M` mute, `Esc` cancel. |
| Fun, depth, feel | Burn/Brand, Vulnerable, Strength, draw and Energy synergies across 29 cards; card lift/cast animation, hit shakes, floating damage, combat log, synthesised sound. |
| Original, offline, single file | Original names, inline-SVG creatures and text; `index.html` (122 KB) with zero external references — no scripts, fonts, images, fetches or network calls. Mirrored at `game/index.html` for the entry layout. |
| Clear instructions | Title-screen panels, contextual combat hints, full Help (`H`) with status glossary, and this file plus `README.md`. |

## Structure (brief criterion 5)

The task requires a single-file game, so `index.html` is organised into nine numbered sections with one job each — utilities/sound, art, card catalogue, foes/relics/potions/events, run+map generation, combat engine, screens/rendering, input/actions, screenshot shots + boot — under descriptive names (`startCombat`, `playCard`, `enemyAct`, `renderMap`, `showReward`, `describeLines`). The entry plumbing (`main.ts`, `serve.ts`, `vendor/makefun-game.ts`, `game/`, `screenshots/`, `shots.json`, `LICENSE`) follows the kit starter so the gate's dossier rebuild matches byte for byte.

## Balance in brief

72 HP, 3 Energy, draw 5; starter deck 5× Cinder Cut, 4× Ash Guard, 1× Kindling Strike (damage, defence, and the Brand lesson from turn one). Normal fights pay 18–28 gold and a card choice; elites pay more, always drop a relic and tilt rare odds; potions drop at 35%/60% with two belt slots. Shop prices (commons 44–58, uncommons 68–88, rares 110–145, relics 90–140, removal 75) make deck-thinning a real mid-run decision. Floor 14 is always a Rest row, so the boss is a fair exam rather than a coin flip.

## Critique and revisions actually made

The entry was screenshot in a real browser and played with scripted mouse/keyboard input; each defect below was found that way and fixed:

1. **Pale attack art (real bug):** CSS used `.card.atk` while the card type is `attack`, so the ember gradient never applied. Fixed; attacks are now ember-orange, skills teal, powers violet.
2. **Screenshot legibility:** the player plate covered the first foe and the boss's name. Enemies now have a clear lane right of a slimmer plate; the arena is shorter so the hand fits 1280×800.
3. **Click precision:** the whole enemy token bobbed infinitely, so automated clicks timed out waiting for it to be still. The bob now animates only the portrait; the clickable body is still.
4. **Reward-card crash (real bug found by playtest):** clicking a reward card itself (not its Take button) pushed an undefined card and threw, because the card element carried no `data-card`. Reward cards now carry their id and the handler validates.
5. **Map banners** sat on node rows/labels; they now sit in the empty band between acts on a backing plate.
6. **Card text collisions:** long names were clipped by the cost orb and effect text ran under the numbered key badge. Name size/padding were tuned, status lines shortened, and effect text now reserves padding so it always clears the key badge.
7. **Code hygiene / risk tightening:** removed a duplicated `art` key, a stray-dot empty potion slot (now a flask outline), dead code (`updateBest` noop branch, unused timers/state), generic combat-opening wording, and the `window.EMBER_SPIRAL` debug backdoor that exposed live game state. The final build was re-verified with a DOM-only playthrough that uses no backdoor.

## Screenshots

Four real headless-browser renders of this exact build at 1280×800: cover = combat (hand, Energy orb, intents, piles, Brand chip), then the branching map, an elite reward with relic, and the boss telegraphing `CHARGING 28`. Each is a whole JPEG under the 256 KiB cap.

## Verification performed

- Inline module syntax-checked with `node --check` (ES module); offline audit confirms zero `http(s):` references, external scripts/links, fetches, `eval`, cookies or service workers in `index.html`.
- Browser playtests with zero JS errors, covering mouse card→foe combat, keyboard play, enemy phase/redraw, potions, reward→map, map-room entry, boss kill→relic→victory, defeat, Rest→Forge→map, Shop purchase and Event outcomes — including a final DOM-only suite (12/12) that plays a full combat to its reward using only visible UI, after the debug backdoor was removed.
- Gate limits measured: `game/index.html` 122,324 B of 1 MiB; `game/` 1 entry of 993, 122,324 B of 48 MiB; dossier 640,513 B of 1.5 MiB with the full source inside the 160 KiB text cap; two `main.ts` runs byte-identical; `serve.ts` smoke-tested at HTTP 200.
