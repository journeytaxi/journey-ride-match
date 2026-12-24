# Journey Ride Match

A free memory card game for the browser. Flip the cards, match every pair and finish with as few moves as you can. Each card shows a ride from the world of a [chauffeur service](https://luxoro.ca/): airport, wedding, corporate, city tour and more.

**[Play the game online](https://journeytaxi.github.io/journey-ride-match/)**

![Gameplay screenshot](docs/screenshot-game.png)

## Contents

- [How to play](#how-to-play)
- [Game modes](#game-modes)
- [Scoring](#scoring)
- [Controls](#controls)
- [Run it on your computer](#run-it-on-your-computer)
- [Publish it with GitHub Pages](#publish-it-with-github-pages)
- [Customize the game](#customize-the-game)
- [Project files](#project-files)
- [Browser support](#browser-support)
- [About the project](#about-the-project)
- [License](#license)

## How to play

1. Open the game in your browser.
2. Pick a mode: **Easy** or **Hard**.
3. Tap or click a card to flip it.
4. Flip a second card. If both cards show the same ride, they stay open.
5. If the cards do not match, they flip back. Remember where they are.
6. Match every pair to win.

The timer starts when you flip your first card. It stops when you match the last pair.

## Game modes

| Mode | Cards | Pairs | Grid |
|------|-------|-------|------|
| Easy | 12 | 6 | 4 columns, 3 rows |
| Hard | 16 | 8 | 4 columns, 4 rows |

## Scoring

- Every two cards you flip count as **one move**.
- Fewer moves is a better score.
- The game saves your **best moves** for each mode in your browser. The score stays on your device.
- Time is shown for fun. It does not change your best score.

## Controls

| Action | Mouse or touch | Keyboard |
|--------|----------------|----------|
| Flip a card | Click or tap | `Tab` to select, then `Enter` or `Space` |
| Switch mode | Click or tap the mode button | `Tab` to select, then `Enter` or `Space` |
| Restart | Click or tap **Restart** | `Tab` to select, then `Enter` or `Space` |

## Run it on your computer

You do not need to install anything. The whole game is one file.

**Option 1: open the file**

1. Download or clone this repository.
2. Double click `index.html`.

**Option 2: use a local server**

```bash
git clone https://github.com/journeytaxi/journey-ride-match.git
cd journey-ride-match
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Publish it with GitHub Pages

1. Open your repository on GitHub.
2. Go to **Settings** and then **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose the **main** branch and the **/ (root)** folder. Click **Save**.
5. Wait one or two minutes. GitHub shows your live link at the top of the Pages screen.

## Customize the game

All code is in `index.html`. You do not need a build step.

- **Change the cards:** edit the `ICONS` list in the script. Each item has an `id`, a `label`, a `name`, a `href` and an inline `svg`.
- **Add more pairs:** add new icons to `ICONS`, then change the number of pairs in the mode buttons and in `setMode`.
- **Change colors:** edit the color values at the top of the `<style>` block (`--gold`, `--bg`, `--panel` and others).
- **Change the links:** edit the `BASE` value and the `href` of each icon.

## Project files

```
journey-ride-match/
├── index.html        The full game (HTML, CSS and JavaScript)
├── README.md         This guide
├── LICENSE           MIT license
└── docs/
    ├── screenshot-game.png
    └── screenshot-win.png
```

## Browser support

Works in current versions of Chrome, Edge, Firefox and Safari, on desktop and mobile. The game uses no external libraries and makes no network requests.

## About the project

Journey Ride Match is made by Journey Taxi. The cards in this game follow real chauffeur services in the Toronto area:

- [Airport transfers](https://luxoro.ca/services/airport-transfers)
- [Corporate travel](https://luxoro.ca/services/corporate-travel)
- [Wedding and special events](https://luxoro.ca/services/wedding-special-events)
- [City tours](https://luxoro.ca/services/city-tours)
- [Long distance travel](https://luxoro.ca/services/long-distance-travel)
- [VIP and executive rides](https://luxoro.ca/services/vip-executive)

To learn more or plan a trip, visit the [chauffeur service website](https://luxoro.ca/).

## License

Released under the [MIT License](LICENSE). You can use, copy and change the game. Please keep the license notice.
