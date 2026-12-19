# Sudoku Solver

![Language: C](https://img.shields.io/badge/language-C-555555)
![Graphics: SDL 1.2](https://img.shields.io/badge/graphics-SDL%201.2-1d4ed8)
![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)

A command-line sudoku solver written in C. It reads one or more 9x9 grids from standard input, solves them by backtracking and prints the results in the terminal, or animates the search in an SDL window.

<p align="center">
  <img src="imgs/preview.gif" width="500" alt="Graphic mode: the Sudoki-bi window filling in a sudoku grid until it shows Resolved">
</p>

## Features

- Solves standard 9x9 sudoku grids with a recursive backtracking search.
- Reads any number of grids in a row from standard input and solves them one after the other.
- Four output modes:
  - **Plain** (default): prints each solved grid.
  - **Colour** (`-c`): prints each digit in its own ANSI colour.
  - **Alternative** (`-a`): prints the starting grid, then the solved grid.
  - **Graphic** (`-g`): opens a 700x700 SDL window and shows the grid being filled in.
- Validates the shape of every grid and reports the faulty line on standard error.
- Ships with sample grids, including a set of 10,000 puzzles, and the expected solutions for several of them.

## How it works

1. **Reading.** The program reads the input 11 lines at a time, one grid per block, until the end of standard input.
2. **Validation.** Each block must be exactly 11 lines of exactly 20 characters: a top and bottom border, nine rows framed by `|`, and only the digits `1` to `9` or spaces inside. Otherwise the program prints an error such as `error : bad width of map line 3` and exits with a failure status. The check is structural only: clues that conflict with each other are not detected.
3. **Solving.** The grid is turned into a 9x9 array (`0` for an empty cell) and solved by recursive backtracking. Cells are visited in reading order; for each empty cell the solver tries the candidates from both ends of the range (1, 9, 2, 8, 3, 7, 4, 6, 5) and keeps the first one that does not already appear in the same row, column or 3x3 box, backtracking when a cell has no valid candidate.
4. **Display.** The solved grid is printed in the same format as the input. When several grids are given, results are separated by a line of `#`. In graphic mode the starting grid is shown for one second, the board is refreshed while the search runs, and the solution is shown for two seconds before moving to the next grid.

## Input format

A grid is drawn with 20-character lines: digits go in the even columns (2, 4, ..., 18) and empty cells are spaces. Files must use Unix (LF) line endings.

```text
|------------------|
| 7 4   5          |
|   2   3 7 8     6|
|           9   5 7|
| 4     7          |
| 9               3|
|           3     2|
| 1 5   9          |
| 2     1 4 7   9  |
|           2   1 4|
|------------------|
```

To solve several grids in one run, put the blocks one after the other with no blank line between them.

## Requirements

- Linux with GCC and GNU Make
- [SDL 1.2](https://www.libsdl.org/) and SDL_ttf 2.0 development files (the build uses `sdl-config`)
- An X11 display for graphic mode

On Debian or Ubuntu:

```bash
sudo apt-get install build-essential libsdl1.2-dev libsdl-ttf2.0-dev
```

## Build

```bash
make all
```

This first builds the helper library `lib/libmy.a`, then the `sudoki-bi` executable. Use `make all` rather than plain `make`, which skips the helper library. Other targets: `make clean` (object files), `make fclean` (objects and binary) and `make re` (full rebuild).

## Usage

The grids are read from standard input:

```bash
./sudoki-bi [-g | -c | -a | -ca] < GRID_FILE
```

| Option | Mode |
| ------ | ---- |
| *(none)* | Plain text output |
| `-c` | Colour output |
| `-a` | Alternative output: the starting grid, then the solution |
| `-ca` | Alternative output in colour |
| `-g` | Graphic mode (SDL window) |

Options are given as a single argument (`-ca`, not `-c -a`). `-g` cannot be combined with the other options.

### Examples

Solve a single grid:

```bash
./sudoki-bi < sudoku/one.txt
```

Show each starting grid next to its solution, in colour:

```bash
./sudoki-bi -ca < sudoku/medium.txt
```

Watch the solver work through 20 grids in a window (press `Esc` or close the window to quit):

```bash
./sudoki-bi -g < sudoku/easy.txt
```

Graphic mode loads its fonts and images from `graphic/` with relative paths, so run it from the repository root.

Check the output against the expected solutions:

```bash
./sudoki-bi < sudoku/hard.txt | diff - sudoku/result_hard.txt
```

Time the solver on 10,000 puzzles:

```bash
time ./sudoki-bi < sudoku/10000_test_sudoku.txt > /dev/null
```

### Sample grids

| File | Content |
| ---- | ------- |
| `sudoku/one.txt` | A single grid |
| `sudoku/easy.txt`, `sudoku/medium.txt`, `sudoku/hard.txt` | 20 grids each |
| `sudoku/test.txt` | 60 grids |
| `sudoku/sparse.txt` | Three nearly empty grids (edge cases) |
| `sudoku/10000_test_sudoku.txt` | 10,000 grids |
| `sudoku/result_*.txt` | Expected plain output for `easy`, `medium`, `hard` and `test` |

## Project structure

```text
.
├── main/            Entry point, option parsing, solving loop and text output
├── prepare/         Reading, validating and converting the input grid
├── backtracing/     Backtracking solver and row, column and box checks
├── graphic/         SDL window and rendering, with its fonts and bitmaps
├── include/         sudoku.h
├── lib/             libmy: I/O helpers, get_next_line and SDL wrappers
├── sudoku/          Sample grids and expected results
├── imgs/            README preview
└── Makefile
```

## License

Distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0). See [`LICENSE`](LICENSE) for more information.
