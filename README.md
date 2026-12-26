# Neon Rush

A fast, neon-lit 2D car racing game that runs in your browser. Dodge traffic, grab coins and see how far you can drive. It is a single `index.html` file with no libraries, no build step and no image or audio files.

## Features

- Scrolling road with moving lane markings, neon edges, curbs and roadside trees
- Enemy cars (some weave side to side), slow trucks, cones and barrels
- Coins to collect (+50) and a bonus for every car you overtake (+10)
- Score, level and speed (km/h) display, with your best score saved in the browser
- 3 lives, brief invulnerability after a crash, screen shake and sparks
- Speed and difficulty rise every level, and the scenery changes (day, desert, night, snow)
- Pause, restart and mute
- Sound effects generated in the browser with the Web Audio API
- Responsive layout that scales to any screen, with on-screen touch buttons on phones and tablets

## How to play

| Action | Keys | Touch |
|---|---|---|
| Steer | Left / Right arrows (or A / D) | Left / right buttons |
| Boost | Up arrow (or W) | Up button |
| Brake | Down arrow (or S) | Down button |
| Pause / resume | P, Space or Esc | Pause button |
| Mute | M | Speaker button |
| Start / restart | Enter or click the button | Tap the button |

Drive through coins, avoid everything else. Every crash costs a life, and the game ends when all three are gone.

## Run it locally

1. Download or clone this repository.
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox or Safari).

No server or install is needed.

## Play online with GitHub Pages

1. Go to **Settings → Pages** in your repository.
2. Under "Build and deployment", choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then save.
4. After a minute the game is live at `https://<your-username>.github.io/<repository-name>/`.

## Project files

- `index.html`: the complete game (HTML, CSS and JavaScript)
- `cover-maker.html`: optional tool that draws the game's cover images at 1920×1080, 800×1200 and 800×800 and lets you download them as PNGs

## Tech

HTML5 Canvas, CSS and vanilla JavaScript. Sounds are synthesized with the Web Audio API, and the best score is kept in `localStorage`.

## Author

Made by Mayank Choudhary.

## License

Released under the MIT License. Add a `LICENSE` file to your repository if you want it to apply formally.
