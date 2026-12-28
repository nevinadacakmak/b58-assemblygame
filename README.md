# b58-assemblygame
April 2025, Final Project (Assembly Game) for the CSCB58, Computer Organization course

A 2D painting game written entirely in MIPS assembly. You play as a paintbrush. It draws straight to a 512x256 bitmap display and reads the keyboard through memory-mapped I/O.

There are six levels, and two kinds of them take turns:

- **Platform levels (1, 3, 5):** jump between platforms and collect three moving palettes. If you fall, the game is over.
- **Painting levels (2, 4, 6):** copy a 5x5 pixel picture with four colours. You need at least 30% accuracy to pass.

Each level has its own time limit. Your score comes from the palettes you collect and how accurate your paintings are.

## Controls

| Where | Keys |
| --- | --- |
| Start menu | `W` `S` to choose, `7` to select |
| Platform levels | `W` `A` `S` `D` to move |
| Painting levels | `W` `A` `S` `D` to move the cursor, `1`-`4` to pick a colour, `5` to paint, `6` to submit |
| Any level | `P` to pause, `R` to restart, `Q` to quit |

## Screenshots

The numbers at the top are the level, the score and the time left.

| Start menu | Level 1: collect the palettes |
| --- | --- |
| ![Start menu with START and EXIT](screenshots/menu.png) | ![Level 1: a paintbrush on a platform, with two paint palettes to collect](screenshots/level-1.png) |

| Level 2: copy the picture | Level 5: more platforms |
| --- | --- |
| ![Level 2: a small pixel face on the left, and the player's copy on the right](screenshots/level-2.png) | ![Level 5: four platforms and two palettes left](screenshots/level-5.png) |

| Level 6: the last picture |
| --- |
| ![Level 6: a pixel landscape on the left, and the player's copy almost done](screenshots/level-6.png) |
