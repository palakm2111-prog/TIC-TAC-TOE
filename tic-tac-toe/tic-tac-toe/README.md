# Tic Tac Toe

A tic tac toe game built with plain HTML, CSS and JavaScript. No frameworks, no build step.

## Features
- Play against the computer (unbeatable, uses the minimax algorithm) or with two players on one device
- Scoreboard for X wins, draws and O wins
- Starting player alternates each round
- Winning line highlighted
- Keyboard and touch friendly, with light and dark themes

## Customize
Open `index.html` and edit:
- Colors in the `:root` block at the top of the `<style>` tag
- Game logic in the `<script>` tag (the `cpuMove()` function picks the computer's move; make it pick random squares for an easier opponent)

## Run it
Open `index.html` in any browser.

## Host it free with GitHub Pages
1. Push this folder to a GitHub repository.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your game will be live at `https://<your-username>.github.io/<repo-name>/`.

## License
MIT
