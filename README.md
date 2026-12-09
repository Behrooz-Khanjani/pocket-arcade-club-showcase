<p align="center">
  <img src="media/banner.png" alt="Pocket Arcade Club" width="100%">
</p>

# Pocket Arcade Club

**An offline Android arcade with 41 original mini-games, built with Godot 4 and GDScript.**
- **Play modes:**
  - Solo against the CPU.
  - Two players on the same screen.
  - A Marathon cup where 2–4 friends compete across several games.
- **No ads, no accounts, no network.**
- **Everything is made in code:** the art, the board textures and the sound effects. The project contains no image or audio files except the launcher icon, which is also rendered by a script.

> The source code is kept private. I'm happy to walk through it, or share access, on request.

---

## In motion

| Air Hockey | Bridge Budget | Sling Critters | Cue Workshop |
|:---:|:---:|:---:|:---:|
| <img src="media/air_hockey.gif" width="165"> | <img src="media/bridge_budget.gif" width="165"> | <img src="media/sling_critters.gif" width="165"> | <img src="media/cue_workshop.gif" width="165"> |
| Real-time CPU opponent, two-finger same-screen play | Build a truss within budget; a static solver decides which beams fail | Rigid-body physics, damage from impact speed | Pool physics, fouls and a rules-aware CPU |

## All 41 games

<img src="media/all-41-games.png" alt="Covers of all 41 games" width="100%">

The games fall into six groups:

| Group | Games |
|---|---|
| **Table sports** | Air Hockey, Flick Football, Paddle Rally, Twin Hoops, Stone Curling |
| **Retro** | Neon Serpents, Brick Current, Orbit Duel, Lunar Landing, Starline Patrol |
| **Racing** | Dustline Rally, Slot Sprint, River Gates, Ridge BMX, Alpine Slalom |
| **Aim & physics** | Pocket Bowling, Dart Circle, Mini Golf Works, Cue Workshop, Tower Tilt, Sling Critters |
| **Puzzle & reflex** | Rail Switch, Marble Maze, Pairs Gallery, Echo Beats, Signal Sprint, Shadow Match, Floodgates, Bridge Budget, Magnetic Catch, Hop Circuit |
| **Board & strategy** | Ludo, Snakes and Ladders, Draughts, Chess, Backgammon, Dots & Boxes, Four Stones, Color Frontier, Reversi, Pocket Mancala |

## Screens

| Home | Library | Chess | Backgammon | Marathon cup |
|:---:|:---:|:---:|:---:|:---:|
| <img src="media/screen-home.png" width="150"> | <img src="media/screen-library.png" width="150"> | <img src="media/screen-chess.png" width="150"> | <img src="media/screen-backgammon.png" width="150"> | <img src="media/screen-cup.png" width="150"> |

| Lunar Landing | Flick Football | Stone Curling | Mini Golf Works | Ludo |
|:---:|:---:|:---:|:---:|:---:|
| <img src="media/screen-lunar_landing.png" width="150"> | <img src="media/screen-flick_football.png" width="150"> | <img src="media/screen-stone_curling.png" width="150"> | <img src="media/screen-mini_golf_works.png" width="150"> | <img src="media/screen-ludo.png" width="150"> |

## Engineering highlights

**Architecture**
- One small contract for every game (`setup → begin → finished(result)`), plus three shared bases for score runs, turn-based boards and disc physics.
- About 13,000 lines of GDScript across 78 scripts.
- A data-driven registry drives the library, covers, setup options, hints and cup scoring.

**Physics written for the games**
- Disc-on-disc collisions with friction for curling, table football and pool.
- Car grip and drift for rally and slot racing.
- Orbital gravity for Orbit Duel.
- A method-of-joints truss solver for Bridge Budget, cached per set of intact beams.
- Godot rigid bodies for Sling Critters.

**Game AI**
- Minimax with alpha-beta pruning for chess, draughts, Reversi, Four Stones and Mancala. It runs on a worker thread, so the screen keeps animating while the CPU thinks.
- Rule-based players for Backgammon, Dots & Boxes and Ludo.
- Real-time opponents for the action games.

**Graphics and sound from code**
- Every cover, board, table and character is drawn with Godot's 2D drawing API.
- Heavy static art (air-hole table, felt, wood grain) is drawn once into cached layers. Only the moving parts redraw each frame.
- Sound effects are synthesised at start-up from tones, noise and envelopes, then played through a small voice pool.

**Local multiplayer**
- Per-finger ownership lets two players use their halves of the screen at once.
- Pause and app-switch release every held finger safely.
- The Marathon engine handles:
  - round robin for 3 players;
  - semifinals and finals for 4 players;
  - shared places on ties;
  - crash-safe saves.

**Quality**
- 17 headless test suites cover game rules, CPU strength (Hard beats Easy), physics outcomes, cup scoring, and a run of every game through the real app with random multi-touch input.
- GitHub Actions runs all suites on every push and builds the Android APK.

## Tech
Godot 4.7 · GDScript · GL Compatibility renderer · Android (arm64-v8a, armeabi-v7a) · GitHub Actions

## Status
All 41 games are complete and tested. Next steps: real-device play-testing and a Google Play release.

---

© 2026 Behrooz Khanjani. All rights reserved. The images and text in this repository may not be reused without permission.
