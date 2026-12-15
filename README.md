# Classic Web Games

A collection of four classic browser-based games built with HTML5, CSS3 and vanilla JavaScript. Each game is a standalone HTML file with embedded styling and game logic.

## Play Online

[**Launch Classic Web Games**](https://satyajeet-byte.github.io/Classic-Web-Games/)

Play all games directly in your browser.
No installation or downloads required.
## Games and controls

| Game | Features | Controls |
| --- | --- | --- |
| [Dino Runner](dinorunner.html) | Pixel-art graphics, variable-height jumps, ducking, day/night cycle and sound | Space / Up to jump; Down to duck or fast-fall; M to mute; touch buttons |
| [Flappy Bird](flappybird.html) | Gravity, pipe obstacles and score tracking | Space, click or tap to flap; Space or click to restart |
| [Snake](snake.html) | Grid movement, food collection, high scores and increasing speed | Arrow keys, WASD or on-screen directional buttons |
| [Tic-Tac-Toe](tictactoe.html) | Local two-player gameplay, win/draw detection, animated winning cells and theme switching | Click or tap a cell; Reset Grid to restart |

## Technologies

- HTML5 and Canvas API
- CSS3, responsive styling and animations
- Vanilla JavaScript, DOM events and game loops
- Browser localStorage for game data and preferences

## Run locally

Prerequisites: a modern web browser; Git is optional if downloading the ZIP instead.

```bash
git clone https://github.com/satyajeet-byte/Classic-Web-Games.git
cd Classic-Web-Games
```

Open `index.html` in your browser. No package installation, build tools, backend or database are required. Alternatively, if Python is installed, run `python -m http.server 8000` in the project directory and visit http://localhost:8000/ for consistent browser storage behavior.

## Project structure

```text
Classic-Web-Games/
├── index.html
├── dinorunner.html
├── flappybird.html
├── snake.html
├── tictactoe.html
├── README.md
└── .gitignore
```

## Contributor

- [Satyajeet Singh](https://github.com/satyajeet-byte)

These browser implementations are inspired by classic games and are not official versions of the original titles.
