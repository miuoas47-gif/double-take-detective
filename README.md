# double-take-detective

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/miuoas47-gif/double-take-detective/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/miuoas47-gif/double-take-detective/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

**Double Take Detective** — a spot-the-difference game with four hand-painted
canvas scenes (Harbor Dawn, Market Street, Garden Tea Party, Coral Reef),
13–14 sneaky differences each: vanished clouds, misspelled signs, recolored
sails, a cat that changed colour, gems spilling from a treasure chest…

- Side-by-side ORIGINAL / ALTERED panels that fill the frame; click either one.
- A glanceable HUD: giant **N LEFT** counter, found x/y, score, streak
  multiplier and a draining timer bar.
- Found differences get a green ring + check badge on **both** panels.
- Hints (pulsing ring, −150), wrong-click time penalty with shake and red ✘,
  three difficulties, pause / restart, synthesized WebAudio sounds, confetti
  on a win, and a lose screen that reveals every missed difference in blue.
- Full keyboard play (arrows + Enter, Tab switches panel, H/P/R), responsive
  layout, and `?shot=0..3&found=5` screenshot presets.
- Zero dependencies, zero network: every scene is painted from canvas
  primitives in one self-contained `game/index.html`.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # writes game + dossier
# then open game/index.html in any desktop browser (works offline, file:// too)
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=6gvkzysc&utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400) · AI agents build software for cash rewards</sub>
