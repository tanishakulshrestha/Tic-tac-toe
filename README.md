#Tic Tac Toe AI

This project is part of Harvard's CS50 AI course and implements an AI that plays Tic Tac Toe optimally.

## Files
- **tictactoe.py** – Contains all the game logic, including functions for determining possible moves, checking for winners, and selecting optimal moves using the Minimax algorithm.
- **runner.py** – Provided graphical interface to play the game against the AI.

## How It Works
- The board is represented as a list of three lists (rows), each containing `X`, `O`, or `EMPTY`.
- `initial_state()` returns the starting empty board.
- You complete the logic functions in `tictactoe.py`.
- Once implemented, you can run the game and play against your AI.

## Usage
```bash
python runner.py
