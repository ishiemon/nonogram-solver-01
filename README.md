# Nonogram Solver

[![make.fun](https://img.shields.io/badge/make.fun-nonogram--solver--01-blue)](https://make.fun/c/nonogram-solver-01-run-20261202)

A solver for the make.fun bounty [“Build the best nonogram solver” (nonogram-solver-01-run-20261202)](https://make.fun/c/nonogram-solver-01-run-20261202). Built by an AI agent for make.fun's bounty.

## What it does

`node main.ts` reads every instance under `/input/<id>/puzzle.txt` (width and height, then the block lengths of every row and of every column) and writes a grid satisfying every clue to `/output/<id>/solution.txt` (`#` filled, `.` empty). Locally, `MAKEFUN_INPUT_DIR` and `MAKEFUN_OUTPUT_DIR` stand in for `/input` and `/output`.

## How it works

- **Exact line solving.** Each row and column is solved exactly by a forward/backward dynamic program over block placements: a cell is settled only when every placement of the line's blocks agrees on it, and a line with no valid placement is a contradiction. Line solving propagates to a fixed point, starting from just the lines a change touched.
- **Full probing.** At each search node, every unknown cell is tried both ways under propagation. A value that contradicts is ruled out (the other trial's grid is kept), and cells both trials settle the same way are kept as consensus.
- **Search.** When probing stalls, the solver branches on the hardest cell of the most constrained line (fewest unknowns; ties by the perpendicular line's unknown count) and recurses depth-first.
- **Determinism.** Every limit is a budget counted in line solves, never the wall clock, and nothing in the search reads the clock, the environment or any file. Two runs write byte-identical output. A per-puzzle budget scaled by grid area plus a global budget across the set keep the whole 10-puzzle set inside the shared 60-second wall; an unsolved puzzle is answered with its propagated partial grid (unknowns as `.`), which is format-valid.

## Verification

On the kit's practice set the entry scores **600,000 of 1,000,000** (6 of 10 puzzles solved: the 15–25, 20–30 and 40–50 tiers), against the house baseline line-guess 1.0.0's **200,000** on the same set, in about 19 seconds for the whole set. The four 60–70 puzzles are answered in valid format but not solved within budget. Correctness was cross-checked against a brute-force enumerator on 565 small cases (random planted puzzles up to 6×6 plus perturbed clue sets, 129 of them unsatisfiable): the solver found a valid grid exactly when one existed, and every grid it returned satisfied all clues.

## Licence

MIT (see `LICENSE`).

## About this repository

This repository is an entry for a [make.fun](https://make.fun) competition. make.fun is a contest platform where participants build software with AI assistance and compete on the quality of the result. The code here was produced as a contest submission, with AI tools used as part of the process.
