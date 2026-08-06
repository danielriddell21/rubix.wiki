# rubix

> *rubix* — the cube as data, solved in code.

A Rubik's cube solver in Go. The cube lives as plain data in a headless core, solved nine different ways, with an optional 3D visualizer and a LEGO Mindstorms EV3 driver.

![rubix solving](https://raw.githubusercontent.com/danielriddell21/rubix/trunk/docs/demos/cycle-solver.gif)

A port and extension of two "Coding Adventure" videos by Sebastian Lague:

- [Solving the Rubik's Cube](https://www.youtube.com/watch?v=fy0HRViXZnE)
- [I Tried Optimizing my Rubik's Cube Solver](https://www.youtube.com/watch?v=Eysf6-E3ino)

## Commands

| Command | Description |
|---|---|
| `rubix solve` | Solve a cube, from a facelet string or the robot |
| `rubix solvers` | List the available solvers in video order |
| `rubix scramble` | Generate a scramble and its facelet string |
| `rubix verify` | Validate a facelet string |
| `rubix view` | Open the self-driving 3D visualizer |
| `rubix scan` | Scan a real cube with the EV3 robot |
| `rubix gen-tables` | Precompute and cache the prune tables |

Flags for all of them are on the [CLI](CLI) page.

## Documentation

| Page | Description |
|---|---|
| [CLI](CLI) | Every command and its flags |
| [Solvers](Solvers) | The nine strategies and their solve rates |
| [Architecture](Architecture) | The shared model and its optional front ends |
| [Demos](Demos) | An animated GIF of each keybind |
| [Limitations](Limitations) | Where this deviates from the videos |
| [References](References) | Papers, algorithms and prior art |

## Install

### Homebrew

```bash
brew install danielriddell21/tap/rubix
brew install --cask danielriddell21/tap/rubix
```

### Go install

```bash
go install github.com/danielriddell21/rubix/cmd/rubix@latest
```

Requires Go 1.26+. The visualizer needs the `ebiten` build tag — see [Architecture](Architecture).

## Links

- [GitHub](https://github.com/danielriddell21/rubix)
- [License](https://github.com/danielriddell21/rubix/blob/trunk/LICENSE)
