# Architecture

Every input path converges on one shared cube model, and every output path fans out from the solver's move list. The visualizer and robot are optional front ends behind build tags, so the default build is pure Go.

```mermaid
flowchart LR
    FS["facelet string"] --> M
    SCAN["EV3 scan<br/>(real cube)"] --> M
    SCR["scramble"] --> M
    M["cube.Cube<br/>(one shared model)"] --> SOL["solver"]
    SOL --> MV["moves"]
    MV --> PR["print"]
    MV --> EX["EV3 execute"]
    M -. live state .-> V["3D view"]
    MV -. animate .-> V
```

## Builds

| Build | Command |
|---|---|
| Headless (default) | `go build ./...` |
| With visualizer | `go build -tags ebiten ./...` |
| EV3 brick | `CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=5 go build -tags ev3 -o rubix-ev3 ./cmd/rubix` |

The headless build is the one that matters for testing: the cube model and all nine [solvers](Solvers) are pure Go with no display or hardware dependency, so `go test ./...` exercises the whole solving path.

`rubix view` is unavailable in the default build, and `rubix scan` / `--execute` need the `ev3` build on the brick itself.
