# Super Mario Engine — EL2003 COAL Semester Project

## Team Members & Module Allocation
- **Student 1 (Roll No.):** [Replace with name & roll no.] — Modules 1, 2, 3, 14, 15
- **Student 2 (Roll No.):** [Replace with name & roll no.] — Modules 4, 5, 6, 13
- **Student 3 (Roll No.):** [Replace with name & roll no.] — Modules 7, 8, 9, 10, 11, 12

## Build & Run Steps (NASM + DOSBox)
1. Assemble into a `.COM` binary using NASM:
   ```bat
   build.bat
   ```
   Or directly:
   ```bat
   nasm -f bin src\mario.asm -o MARIO.COM
   ```
2. Launch DOSBox (v0.74-3 or later), mount the project folder, and run:
   ```text
   mount c .
   c:
   MARIO.COM
   ```

## Controls & Debug Keys
- **Move Left / Right:** Left Arrow (`4Bh`) / Right Arrow (`4Dh`)
- **Run:** Hold Left Shift (`2Ah`)
- **Jump (Variable Height):** Spacebar (`39h`) — hold longer for higher jump, release early while rising to cut upward velocity
- **Menu Navigation:** Up Arrow (`48h`) / Down Arrow (`50h`), Enter (`1Ch`) to select
- **Pause / Resume:** `P` (`19h`) during gameplay
- **Back to Title / Exit:** `Esc` (`01h`) (returns to Title from gameplay/pause, or exits from Title)
- **Debug Keys:**
  - `S` (`1Fh`): Toggle Small / Super form and update HP (`1` or `2`)
  - `C` (`2Eh`): Set coins to `99`
  - `T` (`14h`): Set remaining time to `5` seconds
  - `R` (`13h`): Reset current level state

## Memory Architecture
- **Single-Segment `.COM` (`ORG 100h`):** Code, stack, variables, tile maps, and sprite data reside in the program segment.
- **Off-Screen Frame Buffer:** On startup, `AllocFrameBuffer` shrinks the PSP block to `1000h` paragraphs (64 KB) via `INT 21h, AH=4Ah` and allocates `0FA0h` paragraphs (4,000 paragraphs = 64,000 bytes) via `INT 21h, AH=48h` for VGA Mode 13h (`320x200`). `ClearFrame` fills it with sky colour using `REP STOSW`, and `Present` blits it to `0A000h` using `REP MOVSW`. Freed via `AH=49h` in `CleanExit`.
- **Dual Map Buffers:** `orig_map` holds the immutable `60x12` level tile layout; `work_map` holds mutable runtime tiles and is restored via `REP MOVSB` in `ResetMap`.

## Game States
- `GS_TITLE` (0): Title screen with `START GAME` and `EXIT` menu selection.
- `GS_PLAYING` (1): Active 30 FPS gameplay loop executing physics, AI, collisions, clock, camera, and rendering.
- `GS_PAUSED` (2): Freezes updates and clock while showing a `PAUSED` overlay over the current world (`P` resumes, `Esc` returns to Title).
- `GS_DYING` (3): Death animation (upward hop unless falling in a pit, then gravity fall without tile collisions); decrements lives and transitions to `GS_LIFELOST` or `GS_GAMEOVER`.
- `GS_LIFELOST` (4): Displays `WORLD 1-1` and remaining lives for ~2 seconds before resetting the level and returning to `GS_PLAYING`.
- `GS_WIN` (5): Flag pole slide and walk toward castle door with clock frozen; awards time bonus (`time_left * 50`) and transitions to `GS_COMPLETE`.
- `GS_COMPLETE` (6): Displays coins, time left, time bonus, and final score; `Enter` returns to `GS_TITLE`.
- `GS_GAMEOVER` (7): Displays final score, coins, and time; `Enter` returns to `GS_TITLE`.
- `GS_EXIT` (8): Restores INT 08h (and PIT rate) and INT 09h vectors, frees frame buffer, restores text mode (`03h`), flushes keyboard buffer, and exits via `INT 21h, AH=4Ch`.

## Deviations, Bonus Features & Limitations
- **Deviations:** Super Mario renders a two-tile vertical stack using `sprite_mario` for both halves, and `DrawTile` renders solid/special tiles using `tile_colour` palette fills while sprites/HUD render bitmap/hex-palette art.
- **Bonus Features:** None implemented yet.
- **Limitations:** Single level (`1-1`); no sound effects or multi-frame walk/run sprite animations; relies on DOSBox/Real Mode environment.
