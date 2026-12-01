# Emberfall Vale v6 — a 3D survival game

[![Make the best survival game](https://make.fun/badge/best-survival-game-20261130-2200.svg)](https://make.fun/bounty/best-survival-game-20261130-2200)
[![Rank](https://make.fun/badge/best-survival-game-20261130-2200/arshamax16/survival-game-20261130-v6/rank.svg)](https://make.fun/bounty/best-survival-game-20261130-2200)
[![Reward](https://make.fun/badge/best-survival-game-20261130-2200/arshamax16/survival-game-20261130-v6/reward.svg)](https://make.fun/bounty/best-survival-game-20261130-2200)

An original 3D survival game built for the make.fun **"Make the best survival game"** bounty. Stranded in a valley the sun forgets each night, you chop pines for wood, crack boulders for stone, pick emberberries to stay fed — and raise a campfire before the gloom wolves come down from the ridge.

v6 is the unconditional-E-sleep game: pressing E beside the shelter at night now ALWAYS sleeps — exactly like the Sleep button — with no hug-distance or wolf condition, because v5's 3.0 m hug + 3.0 m wolf guard failed 2/3 in real play (real players stand 3–4 m from the tent centre; the CDP suite staged 2.7 m). A click that lands on nothing in reach now says "Too far" instead of harvesting a nearer different node (clicking a pine from a few metres out used to give berries from the bush at your feet), and quest 1 "Gather wood & stone" now needs both a felled pine AND a split boulder. A first-time player can raise the campfire before dark, quests visibly complete, gathering aims where you point, spent nodes look spent, wolves fight fair, and cooked meat heals.

## Play

Open `game/index.html` in desktop Chrome (or serve `game/` with any static server). No network, no accounts — everything runs from these files.

- **WASD** move · **mouse drag** to look · **Shift** run
- **E / click** gather & attack (chop trees, crack rocks, pick berries, cut fibre grass, fight wolves)
- **1–5** craft: campfire · torch · cook meat · shelter · eat food
- **F** builds a campfire

## Survive

- **Day** is for gathering. **Night** belongs to the gloom wolves — they circle the firelight but will not cross it.
- **Hunger** always drains, faster at night. Eat emberberries, or cook wolf meat at a campfire for a real meal.
- **Cold** bites at night away from fire or shelter. A torch keeps wolves at a distance.
- **Sleep** in a shelter (press E beside it at night) to skip to dawn — it costs hunger.
- Crafting answers danger: wood + stone → campfire; wood + fibre → torch; raw meat + fire → cooked meat; wood + fibre → shelter.

## Tech

- Three.js (vendored minified under `game/vendor/`), plain ES modules, no build step.
- `game/src/` is split by job: `world.js` (terrain, flora, sky, weather), `player.js` (survivor + camera), `creatures.js` (gloom wolves), `inventory.js` (pack + recipes), `hud.js`, `audio.js` (synthesized WebAudio, no files), `shots.js` (screenshot presets), `main.js` (the loop).
- `main.ts` (Node 22, stdlib only) hands the game in: it copies `game/` and `screenshots/` to `/output` and writes `/output/dossier.json` with `buildDossier` from `vendor/makefun-game.ts`.

## License

MIT — see [LICENSE](LICENSE).
