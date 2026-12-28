# button-and-broom-curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/cunong05/button-and-broom-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/cunong05/button-and-broom-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

**Button & Broom** — a complete, original championship curling game that plays
offline in a desktop browser from static files. You are the Crimson skip; the
Azure AI skip reads the house and calls draws, guards and takeouts against you.

## The game

- Top-down sheet with pebbled ice, house rings, hog lines, back line and hack,
  sponsor boards, brush trails and stone trails — end, hammer and score always
  on screen, with stones-remaining pips for both teams.
- **Aim** with the mouse (a dashed guide simulates the real curl physics and
  marks where the stone rests or makes contact). **A/D or Q/E** chooses the
  curl direction, arrow keys fine-tune the line.
- **Hold** mouse or Space to charge the power meter, **release** to deliver.
- **Sweep** with Space or the mouse while your stone slides: sweeping cuts
  friction, straightens the curl and leaves a visible brush trail.
- Real stone physics: spin curl that grows as the stone slows, elastic
  stone-on-stone takeouts, guards, hog-line violations, out-of-play removal.
- Proper curling structure: 8 stones per team per end, alternating deliveries,
  hammer throws last and passes to the team that did not score (blank ends keep
  it), end scoring by closest stones to the button, shot-rock marker, scorecard,
  and 2 / 4 / 6-end matches with a match result screen.
- Synthesized WebAudio sound (delivery, granite clicks, sweeping, scoring) —
  no audio files, no images, no fonts, no network requests at all.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Or open `game/index.html` directly in desktop Chrome. To produce the entry
output (`out/game/`, `out/screenshots/`, `out/dossier.json`) with Node 22.18+:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Layout

- `game/index.html` — the whole game: rendering, physics, AI skip, sound, input.
- `main.ts` — copies `game/` + `screenshots/` to the output and writes
  `dossier.json` with the vendored make.fun library.
- `vendor/makefun-game.ts` — the kit library, copied unchanged.
- `screenshots/` — four real renders of the game (aiming, sweeping, a crowded
  house, and the end scorecard).
- `shots.json` — the deterministic `?shot=` scenes those screenshots came from.

MIT licensed. Original names, art and sounds; not affiliated with any real
curling federation or club. Draw weight sits at about a third of the power
meter; a firm takeout wants roughly half to two-thirds, and sweeping a draw
can stretch it several stone-lengths — call it like a skip.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>
