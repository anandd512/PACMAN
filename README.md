# Pacman, Rebuilt

A from-scratch Pacman in plain JavaScript, built as a learning project to find out where AI-assisted development shines and where a builder's judgment still matters.

**Play it in your browser:** [ananddeshpande.in/projects/pacman](https://ananddeshpande.in/projects/pacman/) · **Full screen:** [ananddeshpande.in/play/pacman](https://ananddeshpande.in/play/pacman/)

<p align="center">
  <img src="docs/screenshots/board.png" alt="A game of Pacman in progress, with Pacman in the maze and the red, pink and cyan ghosts" width="420">
</p>

## How to play

- Click **Start Game**, then use the **arrow keys** to move.
- Eat every dot to win. Power dots are worth more.
- You have three lives. Avoid the ghosts.

## The ghosts

Each ghost runs its own pursuit logic, which is what makes the game feel alive:

| Ghost | Behaviour |
| --- | --- |
| 🔴 Red | Chases you directly |
| 🩷 Pink | Ambushes by aiming a few tiles ahead of where you're heading |
| 🩵 Cyan | Mostly wanders, occasionally gives chase |

## Run it locally

No build step and no dependencies. Open `index.html` in a browser.

## Files

| File | What it is |
| --- | --- |
| `index.html` | Page shell, score bar, and controls |
| `script.js` | Maze, movement, collisions, ghost AI, and the game loop |
| `style.css` | Maze and sprite styling (the board is a DOM grid) |
