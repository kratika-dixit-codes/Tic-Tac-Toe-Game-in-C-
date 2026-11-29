# Tic-Tac-Toe Game in C

A simple, interactive, console-based **Tic-Tac-Toe** game written in the C programming language. Designed for two players to play turn-by-turn in the terminal.

## Features
- **Two-Player Mode:** Play locally with a friend using `X` and `O`.
- **Interactive Grid:** Displays an updated 3x3 board after every move.
- **Win & Draw Detection:** Automatically checks rows, columns, and diagonals for a winner or declares a tie.
- **Input Validation:** Prevents players from overwriting an already occupied cell or entering invalid numbers.

## Concepts Used
- 2D Arrays (for the 3x3 game board)
- Functions (modular code structure)
- Loops & Conditional Statements (`if-else`, `while`)

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com
   ```
2. Compile the code using GCC:
   ```bash
   gcc tic_tac_toe.c -o tic_tac_toe
   ```
3. Run the executable:
   ```bash
   ./tic_tac_toe
   ```
