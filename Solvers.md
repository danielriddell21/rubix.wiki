# Solvers

The nine solvers retrace the progression of the two source videos, from a naive greedy search to a near-optimal multi-reduction solver. Rates are measured over random scrambles.

| # | Strategy | Idea | Solve rate |
|---|---|---|---|
| 1 | `greedy` | Greedy best-first by solved-cubie count | ~10% (often stuck) |
| 2 | `sandwich` | Greedy + backward-search dictionary | ~45% |
| 3 | `oriented` | Orient all edges, then solve with F/B turns removed | ~33% |
| 4 | `cfop` | Cross → F2L → OLL → PLL, staged | 100%, ~55 moves |
| 5 | `domino` | Reduce to the domino state, then solve it | ~99%, ~30 moves |
| 6 | `iddfs` | Domino search via iterative deepening | 100%, ~23 moves |
| 7 | `idastar` | + a lower-bound prune | 100%, ~23 moves |
| 8 | `prune` | + exact prune tables (big speedup) | 100%, ~23 moves |
| 9 | `multi` | Try many reductions, keep the shortest | 100%, ~21 moves |

## Choosing one

`multi` is the default choice when you want the shortest solution. `prune` is the fastest of the guaranteed solvers, but needs its tables built first — see [rubix gen-tables](rubix-gen-tables).

The early solvers are kept deliberately: `greedy`, `sandwich` and `oriented` do **not** always solve the cube, and that is the point — they show why the later reductions are needed.

## Listing them

```bash
rubix solvers
rubix solvers --format json
```

See [rubix solvers](rubix-solvers).

## Using one

```bash
rubix solve --input <54-chars> --strategy multi
```

See [rubix solve](rubix-solve).
