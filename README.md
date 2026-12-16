# Spot the Difference: Snowy London

Original, offline spot-the-difference game for desktop browser (mouse only, 1920×1080).

- Two side-by-side procedurally drawn pixel-art panels of a snowy winter London evening — clock tower, terraced buildings, canal, red double-decker bus, phone box, Christmas tree, snowman, cat, pigeon, duck and more. All art is drawn in code on canvas; no images, fonts, audio files or external resources.
- 5 rounds, **12 differences per round**, **3 hints per round**, wrong clicks cost **10 seconds**, and the next round auto-starts once all 12 are found.
- Animated falling snow is mirrored on both panels so it is never a false difference.
- 18 hand-built difference features; each round randomly selects 12, so replays differ.
- WebAudio beeps generated in code. Single self-contained file, no build step, no install.

## Play

Open `game/index.html` in a desktop browser. That is all.

## Build / grader entry

`main.ts` at the repo root (Node 22, standard library only, nothing installed, no network) copies `game/` and `screenshots/` to `/output` and writes a deterministic `/output/dossier.json` (identical bytes on repeated runs).

## Screenshots

`screenshots/shots.json` lists the screenshots. PNG captures (1920×1080) are still to be added — see `screenshots/README.md` for the shot list.

## License

MIT — see `LICENSE`.

[![make.fun](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/wuchengze088-ai/spot-the-difference-london/rank.svg)
![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/wuchengze088-ai/spot-the-difference-london/reward.svg)
