# Arcade - https://trentvanderveenswl.github.io/Arcade/

A responsive, self-contained browser arcade with four playable games:

- **Chess** — two-player local chess with legal move checking, castling, en passant, promotion, checkmate and stalemate detection, undo, and restart.
- **Checkers** — two-player local checkers with mandatory captures, chained jumps, kings, undo, and restart.
- **Doodle Jump-style platform jumper** — original artwork, bouncing physics, moving platforms, springs, keyboard/touch controls, and a local high score.
- **Tunnel Runner** — an original gravity-shifting endless runner with three lanes, keyboard/touch controls, and a local high score. It does not use *Run 3* artwork, levels, or branding.

## Run locally

Open `index.html` in a modern browser. No build step, server, account, package install, or third-party JavaScript dependency is needed.

## Publish publicly

This is a static site. Upload the folder (or import it as a static project) to a host such as Vercel, Netlify, or GitHub Pages. Set the project root to the folder containing `index.html`; no build command is required. The host will give you a public URL.

Chess and Checkers are pass-and-play for two people sharing the same device. High scores are saved in the browser on the device where the game is played; there is no account or shared leaderboard.
