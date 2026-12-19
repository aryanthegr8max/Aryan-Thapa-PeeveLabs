# PeeveLabs — Godot vertical slice

This branch is reserved for the Godot implementation of PeeveLabs. The original C++ console project remains on the existing branch.

## Project status

The Godot prototype has been reviewed locally and a small set of gameplay defects has been corrected in the working copy:
- The in-game clock now accumulates fractional minutes instead of truncating every frame.
- Cooking now remains active long enough for the player to hit the 3.0–4.8 second quality window; an 8-second timeout marks the dish overcooked.
- Save loading now validates the selected room, position arrays, numeric ranges, and skill dictionaries.

**Important:** These source changes have not yet been committed to this branch. The current ChatGPT GitHub connection can create repository text files, but this session has not established a reliable binary/source-file transfer path from the local working copy. This README is deliberately not claiming that the Godot project is already present or runnable from this branch.

## Planned Godot project layout

```
project.godot
main.tscn
scripts/game.gd
docs/ROADMAP.md
docs/TEST_PLAN.md
```

## Gameplay direction

The first playable slice is intended to include five home areas, top-down movement, autonomous pet behaviour, separate pet needs and relationship values, local save/load, skill progression, Peeve Points, home palette customisation, and a timing-based cooking activity.

Sylvie is a rare visitor: a black cat with yellow eyes and a red neck band. The home is intended to become customisable, cooking and other household activities should grow into proper minigames, and all major systems should award appropriate progression points.

## Runtime validation

A successful source review or GitHub commit is not a substitute for opening the project in Godot 4.3+ and running it. See the test plan once the complete Godot source is present.
