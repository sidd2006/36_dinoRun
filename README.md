# Dino Run

A single-file Pygame endless runner used for a debugging and feature-extension lab. The game provides a readable example of a frame-based game loop, jump physics, obstacle spawning, and collision handling.

[![The runner clears the first obstacle with a score of 52 in a captured game frame.](docs/preview.png)](docs/preview.png)

[Play locally](#run-locally) and press **Space**, **Up** or **W** to jump.

**Stack:** Python · Pygame

## Run locally

Use Python 3.10+ with a desktop display.

```bash
git clone https://github.com/sidd2006/36_dinoRun.git
cd 36_dinoRun
python -m pip install pygame
python game.py
```

| Control | Action |
| --- | --- |
| Space / Up / W | Start or jump |
| Space / Up / W after a collision | Reset to the start screen |
| Close the window | Quit |

## Implemented game loop

- A 900 × 400 window with a target frame rate of 60 FPS.
- Gravity, ground collision, and one jump per landing by default.
- Obstacles with randomized dimensions and spawn intervals.
- A running score and a speed variable that increases during play.
- Start, play, and game-over states.

## Current development status

The committed source is the repair-lab baseline. The high-score comparison in `Game.update()` is reversed, so record-breaking runs are not saved correctly. Three extension hooks—`dino_tint()`, `on_obstacle_passed()`, and `max_jumps()`—are still placeholders.

Those tasks are described in the [original lab guide](docs/LAB_GUIDE.md). They are open work rather than completed features.

## Code guide

All game logic is in [game.py](game.py):

| Component | Responsibility |
| --- | --- |
| `Dino` | Jump state, gravity, and drawing |
| `Obstacle` | Spawn geometry, horizontal motion, and drawing |
| `Game` | State transitions, scoring, collisions, and persistence calls |
| `main()` | Input events, updates, drawing, and frame timing |

The optional high-score file is `dino_highscore.txt` in the current working directory.
