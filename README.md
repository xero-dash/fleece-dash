# Fleece Dash

A browser-based mountain-loop driving game. The game is a single static HTML file and needs no build step.

## Play

Open the published GitHub Pages site, or open `index.html` in a modern browser. Use **WASD** or the arrow keys to drive, **Shift** to boost, **Space** for the handbrake, and **P** or **Esc** to pause. Touch controls are available on mobile.

Multiplayer uses PeerJS signaling and WebRTC. The game also loads fonts from Google Fonts; single-player does not require the multiplayer service.

## Publishing

Pushing to `main` deploys the site with the GitHub Pages workflow in `.github/workflows/pages.yml`.
