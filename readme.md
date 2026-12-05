# Word Master

A Wordle-inspired browser game. Guess a five-letter word in six attempts, with optional hints depending on the difficulty.

**[Play the live demo](https://rotricoo.github.io/Word-Master/)**

## About the project

I started Word Master as an exercise from Brian Holt’s [Complete Intro to Web Development](https://frontendmasters.com/courses/web-development-v3/) course on Frontend Masters. I expanded it to practise separating game logic, state and interface updates into JavaScript modules. I also organised the styles into SCSS partials using BEM.

## What to try

- **Easy:** Start with the first two letters revealed.
- **Medium:** Start with the first letter revealed.
- **Hard:** Play without hints.
- Use the letter feedback to narrow down your guesses, try to beat your time, or switch between light and dark mode.

The game uses an external API for word validation, so keep an internet connection when running it locally.

## Tech stack

HTML · Vanilla JavaScript (ES modules) · SCSS with BEM

## Run locally

From the project folder, run `python3 -m http.server 8000` and open `http://localhost:8000`. You can also serve the folder with VS Code Live Server.
