# The Midnight Study — an escape-room game

Entry for the make.fun bounty "Make the best escape room game" ($100).

You wake at a stranger's desk in a moonlit study. The door is locked,
the clock has stopped at 11:47, and a letter from "E." is the only
explanation. Follow the clue chain — letter, stopped clock, painting,
wall safe, desk drawer, torn page, bookshelf — to find the iron key
and escape before dawn. Three hidden moon coins reward the thorough.

## How to play

- **Mouse / touch:** click anything that looks interesting; hover
  shows what you're examining. Click satchel items to inspect them.
- **Keyboard:** Tab + Enter to examine, Enter to begin, digits for
  the safe keypad, H for a contextual hint, M to mute, Esc to close.
- The puzzle chain is fully clued in-game; hints always point at the
  next step. Your time, moves, hints and moon coins earn a 1–3 star
  escape rating.

## Features

- Single static `game/index.html` (inline SVG scene, no libraries,
  no network requests, works offline, ~36 KB)
- Hand-drawn moonlit study: arched window with moonbeam, flickering
  desk lamp, sliding painting revealing a wall safe, animated
  bookshelf secret compartment, dawn-lit win screen
- Four-step puzzle chain (letter → clock code → brass key → book
  order) plus 3 optional collectibles, inventory satchel, narrative
  message log, contextual hints, timer/move counters
- Synthesized WebAudio sound effects with mute — no audio files
- Title and win screens; deterministic demo states via
  `?shot=room|safe|books|win` for screenshots, `?autotest=1` runs a
  full solution self-test

## Run

Open `game/index.html` in any modern browser, or serve the folder
statically, e.g. `python3 -m http.server` then visit
`http://localhost:8000/game/`. No build step.

Hand-in program (Node 22):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to the output directory and
writes `dossier.json` via the vendored make.fun library in
`vendor/makefun-game.ts`.

Screenshots in `screenshots/` are real renders of the game in headless
Chromium (`?shot=` demo states), JPEG under the size cap.

[![make.fun bounty](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/bunana-can/escape-room/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/bunana-can/escape-room/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
