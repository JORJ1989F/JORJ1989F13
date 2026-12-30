# JORJ1989F13: Neon Borough: After Dark

**Neon Borough: After Dark**. Six districts, one phone, and everybody wants something. The street-crime city in 3D, on foot and at the wheel.

**Neon Borough: After Dark Beta**. The same city with everybody as a stuffed animal: real fur, button eyes and the same jobs. A switch in the picture settings brings the people back.

Part of [J@ck's Projects](https://jorj1989f.github.io/JORJ1989F10/).

| Title | Folder | Size | First version |
| --- | --- | --- | --- |
| Neon Borough: After Dark | `games/neon-borough-4k/` | 15 MB | [Neon Borough](https://jorj1989f.github.io/JORJ1989F08/games/neon-borough/) |
| Neon Borough: After Dark Beta | `games/neon-borough-4k-beta/` | 12 MB + 20 MB | [Neon Borough](https://jorj1989f.github.io/JORJ1989F08/games/neon-borough/) |

## Turn the site on

1. Open **Settings**, then **Pages** in this repository.
2. Under **Branch**, choose **main** and **/ (root)**, then **Save**.
3. After a few minutes it is at https://jorj1989f.github.io/JORJ1989F13/

Each game's folder has a `LICENSES.txt` for the pictures, models, letters and code it uses.

Produced by Jack Orville Rose Jr

How each game was made to load faster: [SPEED.md](SPEED.md)

## The play box, 4K and the F10 menu

Every game page here loads `games/shared/screen.js` first. It starts the game in a box half as wide and half as high as the screen, sets the picture to 4K detail (full screen is 3840 x 2160, the box is its share of that), and lowers the detail by itself if a game runs slow. Phones and tablets fill the screen and keep the game's own detail.

**Big picture** (fills the window) and **Full screen** are buttons under the box, in the top right corner when there is no box, and Alt+Enter works everywhere. A game with its own box tells `screen.js` about it through `window.Box` (`set()` with either `third` or `mode`).

Press F10, or the button under the box, for the options menu (`games/shared/options.js`): more than 200 settings that work in every game. They cover game speed (slow motion to 8x, pause, frame by frame), shaders and filters (2x to 12x upscaling, SuperEagle, 2xSaI, xBR, CRT screens, palettes, art styles; `games/shared/shaders.js`), world mods for 3D games, sound, key and controller remapping, turbo, on-screen readouts, pictures, video recording and presets. Everything starts as the game was made.

Save states are in the same menu: they keep the game's saved progress in slots in your browser, and can be exported to a file and imported again, for one game or for all of them. Loading one restarts the game from that progress.

Adding a game: put `<script src="../shared/screen.js" data-game="folder-name"></script>` straight after `<head>`.
