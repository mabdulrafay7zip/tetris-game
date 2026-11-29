# 🎮 Tetris Game — C++

A complete, classic **Tetris** that runs right in your terminal — written from scratch in modern **C++17** with clean, object-oriented design. No external libraries: just the standard library, ANSI escape codes for colour rendering, and raw terminal input (POSIX `termios` on Linux/macOS, `conio` on Windows).

## ✨ Features

- 🧱 All **7 classic tetrominoes** (I, J, L, O, S, T, Z) with rotation and simple wall kicks
- 🎲 Fair **7-bag randomiser**, like modern Tetris games
- 👉 **Next-piece preview** in the side panel
- 🏆 **Score, level and lines** counters — classic scoring (100/300/500/800 × level)
- 🚀 **Increasing speed** — the game speeds up every 10 lines
- ⏸️ Pause, soft drop and hard drop
- 🎨 Colourful block rendering with a flicker-free single-write frame buffer
- 🧪 Built-in `--selftest` mode that plays 300 pieces against the game logic and verifies it

## 🎬 The board

```
╔════════════════════╗
║                    ║   NEXT:
║                    ║     ██
║        ██          ║     ████
║      ██████        ║
║                    ║   SCORE: 1250
║                    ║   LEVEL: 2
║  ██                ║   LINES: 11
║  ████      ██      ║
║  ██████  ██████    ║
║████████  ████████  ║
║██████████████████  ║
╚════════════════════╝
```

## 🕹️ Controls

| Key | Action |
|---|---|
| `←` / `A` | Move left |
| `→` / `D` | Move right |
| `↓` / `S` | Soft drop (+1 point per cell) |
| `↑` / `W` | Rotate |
| `Space` | Hard drop (+2 points per cell) |
| `P` | Pause / resume |
| `Q` | Quit |

## 🔧 Build & Run

**Linux / macOS:**

```bash
g++ -std=c++17 -O2 -o tetris tetris.cpp
./tetris
```

**Verify the game logic (no terminal needed):**

```bash
./tetris --selftest
# Tetris self-test
#   [OK]   fresh game is not over
#   ...
# SELFTEST: PASS
```

**Windows:**

- *MinGW:* `g++ -std=c++17 -O2 -o tetris.exe tetris.cpp` then run `tetris.exe`
- *Visual Studio:* create an empty C++ console project, add `tetris.cpp`, and build. The code enables ANSI colours on the Windows console automatically.

## 📊 Scoring, speed & self-test

- **Line clears:** 100 / 300 / 500 / 800 points for 1 / 2 / 3 / 4 lines, multiplied by the current level. Soft drop adds +1 point per cell, hard drop +2 per cell.
- **Levels & speed:** level is `lines / 10 + 1`. A piece falls every 800 ms at level 1, 70 ms faster per level, down to a 60 ms floor.
- **Game over:** the game ends when a new piece cannot spawn, or a locked piece sticks out above the top of the 10×20 board. The final screen shows score, lines, level and pieces locked.
- **`--selftest` runs 9 checks** and exits `0` on `SELFTEST: PASS` (or `1` on failure), printing `[OK]` / `[FAIL]` per check: a fresh game starts at level 1 with score 0 and is not over; a piece rotates at spawn; a greedy simulation locks 300 pieces without topping out, clears lines and grows the score; two full rows clear and leave the board empty; and a hard drop lands a piece on the floor.

## 🧩 Pieces, the 7-bag & wall kicks

- **The 7 pieces:** I, J, L, O, S, T, Z — each stored as a 4×4 grid and drawn in its own colour (I cyan, J blue, L yellow, O bright yellow, S green, T magenta, Z red).
- **The 7-bag:** the game keeps a bag holding all 7 pieces, shuffled, and deals them one at a time; when the bag runs out it is refilled and reshuffled. Every run of 7 pieces therefore contains each tetromino exactly once — no piece can starve, unlike pure random draws.
- **Fresh order every game:** the random generator is seeded from the clock when the game starts, so the bag order differs each time you play. (The fixed seeds only show up in `--selftest`, which uses explicit seeds.)
- **Rotation & wall kicks:** rotating turns the piece 90° clockwise inside its 4×4 box. If the rotated shape doesn't fit where it is, the game tries shifting it sideways — offsets 0, −1, +1, −2, +2 — and takes the first that fits. So a piece can still rotate flush against a wall; there are no vertical kicks, and if no offset fits the rotation is simply refused.
- **Spawning:** every piece spawns with its 4×4 box at column 3, top row, on the 10×20 board; if it can't fit there, the game is over.

## 🧠 How it's put together

- `Game` class — pure Tetris logic (board, collision, line clears, scoring, levels, 7-bag RNG). It knows nothing about the terminal, which is what makes the self-test possible.
- `render()` — builds each frame as one string (board + falling piece + side panel) and writes it in a single flush.
- `readKey()` — normalises arrow keys / WASD / space across POSIX terminals and Windows.

---

Built by **Muhammad Abdul Rafay** — [github.com/mabdulrafay7zip](https://github.com/mabdulrafay7zip)
