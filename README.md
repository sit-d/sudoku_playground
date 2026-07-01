# General MxN Sudoku playground

This repository collects experiments and notes about generalized Sudoku puzzles: Wolfram Language constraint encodings, an assembly backtracking solver, and saved large-puzzle result grids.

The original dated research notes are preserved in [`readme.txt`](readme.txt).

## Repository map

| Path | Purpose |
| --- | --- |
| [`Sudoku.asm`](Sudoku.asm) | 9x9 recursive backtracking solver written for flat assembler. It imports `msvcrt` and uses the fasm `format/format.inc` include. |
| [`wls/Sudoku3.wls`](wls/Sudoku3.wls) | WolframScript SAT formulation for the standard 3x3-block / 9x9 puzzle. |
| [`wls/Sudoku4.wls`](wls/Sudoku4.wls) | WolframScript SAT formulation for a 4x4-block / 16x16 puzzle. |
| [`wls/Sudoku5.wls`](wls/Sudoku5.wls) | WolframScript SAT formulation for a 5x5-block / 25x25 puzzle. |
| [`wls/*.nb`](wls/) | Mathematica notebooks corresponding to exploratory Wolfram Language runs. |
| [`results/`](results/) | Saved large-grid puzzle/result examples, including 2x5, 2x6, 3x4, 3x5, 4x4, 4x5, and 5x5 cases. |

## Running the WolframScript examples

With WolframScript installed, run an example from the repository root:

```sh
wolframscript -file wls/Sudoku3.wls
wolframscript -file wls/Sudoku4.wls
wolframscript -file wls/Sudoku5.wls
```

Each script builds the binary constraint formula, applies the checked-in puzzle givens, prints the constraint-set size, and prints the solved grid as a table. The 25x25 script is intentionally larger and may take noticeably longer than the 9x9 example.

## Assembly solver

[`Sudoku.asm`](Sudoku.asm) contains a compact 9x9 recursive backtracking solver for fasm on Windows/PE64. It expects the fasm include tree containing `format/format.inc` to be available, for example by assembling from an environment where the fasm include path is configured.

## Result files

The checked-in `results/` text files are named by block size and clue count where possible:

| File | First line / note |
| --- | --- |
| [`results/S2x5_G22.txt`](results/S2x5_G22.txt) | `Clue 22, 2x5` |
| [`results/S2x6_G32.txt`](results/S2x6_G32.txt) | `Clue 32, 2x6` |
| [`results/S3x4_G30.txt`](results/S3x4_G30.txt) | `Clue 30, 3x4` |
| [`results/S3x5_G48.txt`](results/S3x5_G48.txt) | `Clue 48, 3x5` |
| [`results/S4_G55.txt`](results/S4_G55.txt) | 16x16 grid data |
| [`results/S4_G56.txt`](results/S4_G56.txt) | `T_Shirakawa 2011.May.7` |
| [`results/S4x5_G91.txt`](results/S4x5_G91.txt) | 20x20 grid data |
| [`results/S5_G146.txt`](results/S5_G146.txt) | 25x25 grid data |

The PNGs in `results/` provide visual snapshots for the corresponding 4x4-block and 5x5-block examples.

## License

This project is released under the Unlicense; see [`LICENSE`](LICENSE).
