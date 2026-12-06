# Chess AI

An interactive desktop Chess game written in Python using Pygame. Play against an AI opponent powered by an opening book and Minimax search, or switch to local Player vs. Player mode.

## Description

Chess AI is a 2D desktop chess game built in Python with Pygame. It features an 800 x 800 board, drag and drop piece movement, legal move highlighting, multiple board themes, move/capture sound effects, and a configurable AI opponent.

## Preview

- Starting Point

![Chess Start Point](./screenshots/starting_point.png)

- Gameplay

![Chess Gameplay](./screenshots/gameplay.png)

## Getting Started

### Dependencies

- Python 3.8 or higher
- Pygame (`pygame`)
- Any OS with a display (Windows, macOS, Linux)

### Installing

1. Clone the repo:

```bash
git clone https://github.com/pari0192/Chess.git
```

2. Navigate into the project folder:

```bash
cd Chess
```

3. Install Pygame:

```bash
pip install pygame
```

### Run the game from the root folder

> **Note:** Make sure you run the command from the project root directory so the game can locate the `assets/` folder.

## Features

- Drag and drop piece movement with hover and valid-move highlights
- Two game modes: **Player vs. AI** (default) and **Player vs. Player**
- AI opponent using an opening book and Minimax evaluation with configurable depth
- 4 switchable board color themes (`green`, `brown`, `blue`, `gray`)
- Sound effects for piece moves and captures
- Instant game reset at any time

## Folder Structure

```text
assets/
    images/
        imgs-80px/
        imgs-128px/
    sounds/
        capture.wav
        move.wav
docs/
    UML.jpeg
src/
    ai.py
    board.py
    book.py
    color.py
    config.py
    const.py
    dragger.py
    game.py
    main.py
    move.py
    node.py
    piece.py
    sound.py
    square.py
    theme.py
README.md
```

## How to Run

```bash
python src/main.py
```

(or `python3 src/main.py` depending on your system) from the root terminal of the project.

## GamePlay

- The game opens in an **800x800** window (with White to move first)
- **Click and drag** a piece with the mouse to move it to a highlighted valid square
- Press **`a`** to toggle between **AI** mode and **PvP** (2-player local) mode
- Press **`3`** or **`4`** to set the AI search depth (`3` = faster, `4` = stronger)
- Press **`t`** to cycle through board themes (`green`, `brown`, `blue`, `gray`)
- Press **`r`** to reset and restart the game

## Help

If you get a `command not found: python` or `No module named 'pygame'` error:

- Download Python from https://www.python.org/downloads/
- Install Pygame with:

```bash
pip install pygame
```

If assets fail to load (`FileNotFoundError`), make sure you are running `python src/main.py` from the root repository folder rather than inside `src/`.

## Release

[![Release](https://img.shields.io/github/v/release/pari0192/Chess)](https://github.com/pari0192/Chess/releases/latest)

## License

MIT License © 2026. Free to use, modify and distribute.