# Memory Game

A browser-based card matching game built with HTML, CSS, and JavaScript. Flip cards, find matching pairs, and complete each level before the timer expires.

**Live demo:** https://tanbir-638.github.io/memory-game/

<img width="554" height="866" alt="image" src="https://github.com/user-attachments/assets/4cb168ae-7fb7-46cf-a3dd-54b6ded82e0b" />

## Features

- 8 icon pairs in the base 4 x 4 layout
- Six difficulty levels from 2 x 2 through 8 x 8
- Countdown timer and move counter
- Matched-card progress tracking
- Guest leaderboards stored in browser local storage
- Optional signup, login, logout, and server-backed scores
- Responsive layout for desktop and mobile

## Play

1. Open the live demo or serve the repository locally.
2. Choose a level from the level selector.
3. Click **Start**.
4. Flip two cards at a time to find matching pairs.
5. Complete the board before the countdown reaches the level limit.

Use **Refresh** to reset the current board and timer.

## Run locally

The repository is a static build and can be served with any local HTTP server:

```bash
git clone https://github.com/TAnbiR-638/memory-game.git
cd memory-game
python3 -m http.server 8080
```

Visit `http://localhost:8080`.

## Optional API and authentication

The game checks `window.APP_CONFIG.apiBaseUrl` and otherwise uses:

```text
http://localhost:3000/api
```

With no running API, guest mode remains available and scores are saved locally. An API at that base URL can provide signup, login, session lookup, game score submission, and level leaderboards.

To configure a deployed API before the built JavaScript loads, set:

```html
<script>
  window.APP_CONFIG = { apiBaseUrl: "https://your-api.example.com/api" };
</script>
```

## Project structure

```text
.
├── index.html
└── assets/
    ├── index-BDsloO1u.js
    └── index-Dt9B_FmU.css
```

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript
- Local Storage
- Optional REST API integration
