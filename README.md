# C++ Terminal Arcade: Rogue Crawler

A small ASCII dungeon crawler that runs in your terminal, written in a single C++ file with no libraries.

Walk through the maze and collect all 4 gems (`.`) to win. Each gem is worth 100 points.

```
################
#P         .   #
#   #   ###### #
#   ###      # #
#   #   # .  # #
# . #   ###### #
#   #   #      #
#   #      # . #
#       ########
################
```

## Controls
- `W` `A` `S` `D` — move
- `Q` — quit

## How it works
- Reads one key at a time without waiting for Enter, by switching the terminal out of canonical mode with `termios`.
- Redraws the screen each turn with ANSI escape codes.
- The level is a grid of strings; walls (`#`) block movement and gems are removed when collected.

## Build and run
Works on macOS and Linux (uses `termios`, so not native Windows):

```sh
clang++ -Wall -Wextra -std=c++17 main.cpp -o crawler && ./crawler
```

`g++` works too: replace `clang++` with `g++`.
