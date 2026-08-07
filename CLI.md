# CLI

```
rubix <command> [flags]
```

Commands that produce results — `solve`, `scramble`, `solvers` and `replica`/`compare` — share two output flags:

| Flag | Default | Description |
|---|---|---|
| `--format <fmt>` | `text` | Output format: `text`, `json`, or `csv` |
| `--output <file>` | stdout | Write output to this file |

---

## rubix solve

Solve a cube, from a facelet string or the robot.

| Flag | Default | Description |
|---|---|---|
| `--input <54-chars>` | — | Facelet string (URFDLB), or `@-` for stdin |
| `--scan` | `false` | Scan the cube with the robot instead of `--input` |
| `--strategy <name>` | `prune` | Solver to use — see [Solvers](Solvers) |
| `--execute` | `false` | Run the solution on the robot |
| `--view` | `false` | Animate the solution in the visualizer (needs `-tags ebiten`) |

```bash
rubix solve --input <54-chars> --strategy multi
rubix solve --input <54-chars> --strategy multi --format json
rubix solve --scan --execute
```

Note the default strategy is `prune`, not `multi`. `prune` is the fastest guaranteed solver; `multi` produces the shortest solutions.

---

## rubix solvers

List the available solvers in video order.

```bash
rubix solvers
rubix solvers --format json
```

---

## rubix scramble

Generate a scramble and its facelet string.

| Flag | Default | Description |
|---|---|---|
| `--n <n>` | `25` | Number of random moves |
| `--seed <n>` | `0` | Random seed |

```bash
rubix scramble --n 25 --seed 1
rubix scramble --n 30 --format csv --output scrambles.csv
```

---

## rubix verify

Validate a facelet string.

| Flag | Default | Description |
|---|---|---|
| `--input <54-chars>` | — | Facelet string, or `@-` for stdin |

```bash
rubix verify --input <54-chars>
echo "<54-chars>" | rubix verify --input @-
```

---

## rubix view

Open the self-driving visualizer. It scrambles and solves on its own.

| Flag | Default | Description |
|---|---|---|
| `--seed <n>` | `0` | Scramble seed. `0` is random each run; set it to replay the same scrambles |

Needs the `ebiten` build tag:

```bash
go run -tags ebiten ./cmd/rubix view
```

### Keybinds

| Input | Action |
|---|---|
| Drag / arrow keys | Orbit |
| `Shift` + `↑`/`↓`, or scroll wheel | Zoom |
| `space` | Unfold to a flat net |
| `x` | X-ray (see all sides) |
| `r` | New scramble (all windows) |
| `s` | Switch this window's solver |
| `+` / `-` | Open / close another cube window |

Orbit, zoom, x-ray, unfold and the move list stay in sync across every open window. See [Demos](Demos) for an animated GIF of each keybind.

<details>
<summary>Linux: OpenGL/X11 libraries</summary>

```bash
sudo apt install libgl1-mesa-dev libxrandr-dev libxcursor-dev libxinerama-dev libxi-dev
```
</details>

---

## rubix scan

Scan a real cube with the EV3 robot and print its facelets. Requires the `ev3` build — see [Architecture](Architecture).

```bash
rubix scan
```

---

## rubix gen-tables

Precompute and cache the prune tables used by the `prune` and `multi` solvers.

```bash
rubix gen-tables
```

Run this once before relying on `--strategy prune` for timing comparisons; without the cache the first solve pays the build cost.
