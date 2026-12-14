# Chess

A chess engine core in C++20, with a small SFML board to play moves on. I'm building it from scratch to learn modern C++ and how fast chess programs work under the hood.

## How it works

- **Bitboards.** Piece sets are 64-bit integers, so moves and attacks come from shifts and masks instead of looping over squares.
- **16-bit moves.** From square (6 bits), to square (6 bits), and a move flag (4 bits), packed into one `uint16_t`.
- **Fixed-size move lists.** 256 moves in a plain array, so generating moves does no heap allocation.
- **Magic bitboards.** Rook and bishop attacks are a mask, a multiply, a shift, and a table lookup. Queens combine the two.

```cpp
const Bitboard blockers = occupied & entry.mask;
const std::size_t key = (blockers * entry.magic) >> entry.shift;
return entry.attacks[key];
```

The magic numbers come from [`tools/MagicGenerator.cpp`](tools/MagicGenerator.cpp). It tries sparse random 64-bit multipliers for each square until one maps every possible blocker layout to a slot without a conflicting collision. The results are saved in a header, and the attack tables are built once at startup.

## Current state

Move generation is pseudo-legal and covers every piece, plus castling and en passant. It doesn't yet filter out moves that leave your own king in check, and pawn promotion is only partly done: pushes are flagged as queen promotions, while captures onto the last rank are treated as normal captures.

## Build

Needs CMake 3.20+, a C++20 compiler, and SFML 2.5+ (2.x, not 3).

```bash
brew install sfml@2              # macOS
sudo apt install libsfml-dev     # Debian/Ubuntu, if it ships SFML 2.x

cmake -S . -B build
cmake --build build
./build/chess
```

Run it from the repo root so it can find `assets/`. Drag pieces to move them. Pass `--debug-bb` to print bitboards.

To regenerate the magic numbers, also from the repo root:

```bash
./build/magic_generator
```

## Layout

| Path | What's there |
| --- | --- |
| `src/core` | Position, attacks, board geometry |
| `src/core/magic` | Magic bitboard tables and lookups |
| `src/core/movegen` | Move generation, king safety (in progress) |
| `src/ui` | SFML board and drag-and-drop input |
| `tools` | Magic number generator |
| `documents` | Notes I wrote along the way |
