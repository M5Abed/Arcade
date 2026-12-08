# Arcade

A console arcade hub in C++ — pick a game and play it, all from one menu.

## Games

1. **Guessing Game** — guess the number
2. **Rock, Paper, Scissors**
3. **Tic Tac Toe**
4. **Connect Four**
5. **Hangman**
6. **Memory Game** — 4×4 matching game

## How it works

Built with OOP in C++17. Each game is its own class (`Guessing`, `RockPaperScissors`, `TicTacToe`, `Connect4`, `Hangman`, `MemoryGame`) with a `play()` method, chosen from a menu in `main.cpp`.

## Build & run

Requires CMake 3.26+ and a C++17 compiler.

```bash
cmake -S . -B build
cmake --build build
./build/Arcade_hub
```

On Windows, build with Visual Studio / CLion and run `Arcade_hub.exe`.

## Project structure

- `main.cpp` — menu, game selection
- `Game.h` / `Game.cpp` — all game classes
- `CMakeLists.txt` — CMake build, C++17, statically linked

## Author

Mohamed Abed ([@M5Abed](https://github.com/M5Abed))
