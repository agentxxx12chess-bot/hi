# Family Chess Academy

A single-page chess site for families: play against 13 computer opponents, explore 10,000+ openings and learn together. No build step, no dependencies. Just one `index.html`.

## Features

- Full chess rules: castling, en passant, promotion, check, checkmate, stalemate
- Play as White or Black (the board flips automatically)
- 13 opponents from "Family Bot" (beginner) to "Rybka" (strongest), each with its own strength and playing style
- Opening explorer with ECO codes, load any opening onto the board
- 2-player mode, undo, move list, captured pieces
- Responsive, works on desktop and mobile

## About the engines

The original Arena engines (Rybka, ProDeo, Spike, ...) are Windows programs and cannot run in a browser. In this project each one is **recreated as a playable personality** using a built-in search (alpha-beta, quiescence, piece-square tables) with its own depth, time limit, randomness and aggression. They are not the real engine code, and the star ratings are rough estimates, not Elo values.

## Run locally

Open `index.html` in any modern browser.

## Publish with GitHub Pages

1. Push this folder to a GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.
