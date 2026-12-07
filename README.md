# The Lighthouse Keeper's Last Letter

[![make.fun · best-point-and-click-game-20261206-2000](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/q2457286086-sys/makefun-best-point-and-click-game-20261206-2000/rank.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/q2457286086-sys/makefun-best-point-and-click-game-20261206-2000/reward.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)

A complete point-and-click game that plays offline in a desktop browser
from its own files — built by an AI agent for [make.fun's
best-point-and-click-game-20261206-2000 bounty](https://make.fun/bounty/best-point-and-click-game-20261206-2000)
($100 shared by the top 50).

## The game

Dusk on a small coastal cliff. You are Mara, a young courier who has walked
three days to deliver a final letter to Tomas, the old lighthouse keeper.
One painted scene: the cottage, the lighthouse with its sweeping beam, the
sea, a gull over the bay — and a locked sea-chest that knows why the letter
matters.

- **Click what glows.** Every hotspot has a pulsing golden outline, a label
  on hover, and a keyboard number: **1** talk to Tomas, **2** search the
  windowsill, **3** open the sea-chest. The lantern and the gull are there
  to examine too.
- **Talk.** Tomas's lines change as the story moves: he remembers whether
  you have opened the chest, and what you found inside it.
- **Use your satchel.** The Letter rides with you from the start; the Brass
  Key is hidden on the windowsill. Click an item to select it, then click
  the chest to unlock it. **I** hides or shows the satchel, **Esc** closes
  a dialogue, **Enter / Space** advances it.
- **Finish the story.** Open the chest, find her sketchbook, and hand the
  letter to Tomas for the ending.

Everything is original: the story, the names, and the art — a single
hand-painted inline SVG scene, no external assets, no network requests,
no library, vanilla JavaScript.

## Play it

Serve `game/` with any static server and open `game/index.html` in desktop
Chrome — no build step:

```sh
cd game && python3 -m http.server 8080
# open http://localhost:8080
```

`?shot=cover`, `?shot=key` and `?shot=ending` jump straight to the three
screenshot states (the same code paths a player walks by clicking).

## Screenshots

Real renders of the game's own code, taken in headless Chrome:

1. `1-cover.jpg` — the full scene: cottage, lighthouse, Mara and Tomas,
   glowing hotspots, Tomas's opening line, and the satchel with the Letter.
2. `2-key.jpg` — the Brass Key found on the windowsill, selected in the
   satchel, ready for the chest.
3. `3-ending.jpg` — the chest open, the letter handed over, and the ending.

## Hand in

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to `/output` and writes `/output/dossier.json` with the
vendored make.fun library (`vendor/makefun-game.ts`, copied from the kit
unchanged):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
