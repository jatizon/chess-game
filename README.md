# Chess Game

A graphical chess game in C++ with SFML, built in 2023. You play by dragging pieces with the mouse; only legal moves are accepted, and the game ends automatically on checkmate or stalemate.

![Game screenshot](https://github.com/JosalbertoTizon/chess_game/assets/129426842/9667b401-7619-4a2f-b57c-bee036ef3bce)

## Features

- Drag-and-drop piece movement with the mouse
- Move legality enforced according to the rules of chess
- Automatic game-over detection (checkmate and stalemate), with win/draw screens
- Piece sprites for both sides (`Piece_Sprites/`)

## Limitations

En passant, castling, and pawn promotion are not implemented.

## Tech stack

C++ · SFML (Graphics/Window/System)

## How to build and run

Requires a C++ compiler and SFML installed (e.g. `libsfml-dev` on Debian/Ubuntu):

```bash
g++ -std=c++17 main.cpp chess.cpp graphics.cpp -o chess_game \
    -lsfml-graphics -lsfml-window -lsfml-system
./chess_game
```

Run it from the repository root so the sprites in `Piece_Sprites/` are found.

## Architecture

- `chess.hpp` / `chess.cpp` — board state and move rules
- `graphics.cpp` — SFML rendering and mouse interaction
- `main.cpp` — entry point and game loop

## License

MIT — see [LICENSE](LICENSE).
