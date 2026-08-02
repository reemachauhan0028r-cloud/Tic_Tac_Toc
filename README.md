# ❌⭕ Tic-Tac-Toe

A classic 2-player Tic-Tac-Toe game built with plain HTML, CSS, and JavaScript.

## Overview

A simple, browser-based Tic-Tac-Toe game for two players (X and O) on the same device — no frameworks, no dependencies, just vanilla JS.

## Features

- 🎮 Classic 3×3 grid, 2-player turn-based gameplay (O goes first)
- 🏆 Automatic win detection across all 8 winning patterns (rows, columns, diagonals)
- 🤝 Draw detection when the board fills up with no winner
- 🔁 **New Game** button to start over after a win/draw
- ♻️ **Reset Game** button to clear the board at any time
- 💬 Winner/draw message popup

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript (no frameworks or libraries)

## Project Structure

```
Tic_Tac_Toc/
├── index.html      # Game markup (board, buttons, message container)
├── style.css        # Styling
└── app.js            # Game logic (turns, win/draw detection, reset)
```

## Getting Started

No build tools or installation needed — just open the game in your browser.

### Option 1: Open directly

Double-click `index.html`, or open it in your browser:

```
file:///path/to/Tic_Tac_Toc/index.html
```

### Option 2: Run with a local server (recommended)

```bash
git clone https://github.com/reemachauhan0028r-cloud/Tic_Tac_Toc.git
cd Tic_Tac_Toc
python -m http.server 8000
```

Then open **http://localhost:8000** in your browser.

## How to Play

1. Player **O** always goes first, then players alternate turns.
2. Click any empty box to place your mark.
3. The first player to align three of their marks in a row, column, or diagonal wins.
4. If all 9 boxes fill up with no winner, the game ends in a draw.
5. Click **New Game** or **Reset Game** to play again.



## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to change.
