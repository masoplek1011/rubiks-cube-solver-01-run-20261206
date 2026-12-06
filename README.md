[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/masoplek1011/rubiks-cube-solver-01-run-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/masoplek1011/rubiks-cube-solver-01-run-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

# Rubik's Cube Solver

A fast, deterministic 3x3x3 Rubik's Cube solver written in plain TypeScript
(Node 22, standard library only, no dependencies, no network). It reads each
scrambled cube from `cube.txt` (54-letter facelet string, Kociemba order
U, R, F, D, L, B) and writes the shortest solution it can find to
`solution.txt`, as space-separated moves in the half-turn metric.

## How it works

Kociemba's two-phase algorithm, implemented from scratch with iterative
deepening (IDA*) search:

- **Phase 1** brings the cube into subgroup G1 (all edges and corners
  oriented, the four UD-slice edges back in the slice). It is guided by
  pruning tables built at runtime by BFS from the solved state, including a
  combined corner-twist + edge-flip table (2187 x 2048) that sees nine moves
  ahead, plus twist/flip x slice-combination tables.
- **Phase 2** solves inside G1 with the ten moves
  {U, U2, U', D, D2, D', R2, L2, F2, B2}, guided by combined
  corner-permutation x slice-permutation and edge-permutation x
  slice-permutation pruning tables.
- The search tries **many phase-1 endpoints**, not just the first: it
  enumerates endpoints at every phase-1 depth and solves phase 2 minimally
  for each promising one, because the first phase-1 prefix is rarely
  phase-2 optimal. Phase-2 moves are tried best-heuristic-first, and a
  transposition fail-cache shares proven-dead phase-2 subtrees between
  endpoints. A depth-13 phase-1 pass runs for cubes still above 20 moves.
  Adjacent turns of the same face are merged at the phase junction.
- The search is bounded by a fixed **node count**, never by wall time, so two
  runs produce byte-identical output. On the practice set it averages 19.7
  moves per cube (score 672,250/1,000,000) in roughly 28 seconds for all ten
  cubes, well inside the 60-second limit.

## Run it locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

`MAKEFUN_INPUT_DIR` defaults to `/input` and `MAKEFUN_OUTPUT_DIR` to
`/output`; the program creates `/output/<id>/` itself and writes only there.
