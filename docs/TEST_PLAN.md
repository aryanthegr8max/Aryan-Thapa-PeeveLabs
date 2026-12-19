# PeeveLabs Godot validation plan

## Static checks
- Confirm project.godot points to main.tscn.
- Confirm main.tscn attaches scripts/game.gd.
- Confirm all five rooms are present: Hallway, Living Room, Kitchen, Bedroom, and Garden.
- Confirm save/load, progression, pet interaction, cooking, and home customisation entry points exist.
- Confirm no external assets or plugins are required for the starter scene.

## Runtime checks (Godot 4.3+ required)
1. Import the project and run the main scene without parse errors.
2. Check room buttons and keyboard shortcuts 1–5.
3. Check WASD/arrow movement and touch controls, including release behaviour.
4. Test pet interactions that are accepted and declined.
5. Feed the pet and use the toy; verify need values remain between 0 and 100.
6. In the Kitchen, plate around 3.0–4.8 seconds for the best cooking result; test early and overcooked outcomes.
7. Change the house palette.
8. Save, restart, load, and verify pet state, inventory, currency, PP, XP, skills, room, and decor.
9. Test missing and malformed save files.
10. Leave the game running to confirm the in-game clock advances and rolls over to the next day.

## Current limitation
No Godot executable or graphical editor is available in the current execution environment. Runtime checks must therefore be performed on a machine with Godot installed. Do not describe the game as runtime-tested until these checks have been completed.
