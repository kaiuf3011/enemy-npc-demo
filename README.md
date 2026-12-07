# Enemy NPC: live state machine

A playable WebGL demo of the AI-based enemy NPC built during my Game Development with AI/ML internship at Juego Studios, Bengaluru (Sep 2026).

The enemy follows the same rules as the Unity/C# version:

| State | Rule |
|---|---|
| Patrol | Walks between waypoints until the player is inside the detection range |
| Chase | Moves toward the player; returns once the player is beyond 1.15 × the detection range |
| Attack | Winds up and strikes inside the attack range, with a cooldown |
| Return | Walks back to the nearest waypoint, then resumes patrol |

## Run it

Open `index.html` in a browser. No build step and no dependencies: plain WebGL 1 and JavaScript, with fonts from Google Fonts.

## Controls

- **WASD / arrow keys:** move · **Shift:** sprint · **P:** pause
- Press and hold on the game view to walk toward the pointer (works on touch screens)
- The Inspector panel tunes detection range, attack range and enemy speed live
- Toggles for range rings, night lighting and rain

## Notes

All pixel art is original, drawn procedurally in code at load time in a lush top-down 16-bit style: cliffs, waterfalls, blossom trees, day/night lighting and optional rain.

Author: Kaiuf M · B.E. CSE (AI & ML), Rathinam Technical Campus
