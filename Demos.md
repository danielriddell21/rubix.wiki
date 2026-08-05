# Visualizer demos

A short animated GIF for each keybind in the 3D visualizer
(`go run -tags ebiten ./cmd/rubix view`). The visualizer is self-driving â€” it scrambles and
solves on its own â€” and these clips show what each key does on top of that.

Regenerate every GIF with [`just demos`](../justfile) (needs the `ebiten` build and a display;
each clip uses `--seed 1` so they reproduce). The recordings are produced by the visualizer's
own frame recorder via the `--record`, `--record-frames`, `--record-fps`, `--record-scale` and
`--record-keys` flags.

## `space` â€” unfold to a flat net
Morphs the cube between its solid 3D form and a flat unfolded net.

![unfold](https://raw.githubusercontent.com/danielriddell21/rubix/trunk/docs/demos/unfold.gif)

## `x` â€” x-ray
Hides the plastic body so every sticker (including the far sides) is visible at once.

![x-ray](https://raw.githubusercontent.com/danielriddell21/rubix/trunk/docs/demos/xray.gif)

## `r` â€” new scramble
Re-scrambles the cube and kicks off a fresh solve.

![rescramble](https://raw.githubusercontent.com/danielriddell21/rubix/trunk/docs/demos/rescramble.gif)

## `s` â€” switch solver
Cycles the focused cube to the next solver strategy and re-solves with it.

![cycle solver](https://raw.githubusercontent.com/danielriddell21/rubix/trunk/docs/demos/cycle-solver.gif)

## `m` â€” toggle move list
Shows or hides the running list of solution moves.

![move list](https://raw.githubusercontent.com/danielriddell21/rubix/trunk/docs/demos/move-list.gif)

## arrow keys â€” orbit
Orbits the camera around the cube (mouse drag does the same).

![orbit](https://raw.githubusercontent.com/danielriddell21/rubix/trunk/docs/demos/orbit.gif)

## `shift` + â†‘/â†“ â€” zoom
Zooms in and out (the scroll wheel does the same).

![zoom](https://raw.githubusercontent.com/danielriddell21/rubix/trunk/docs/demos/zoom.gif)

## `+` / `-` â€” open/close cube windows
Each cube gets its own window. Pressing `+` opens another cube window and `-` closes the
newest; the single window you launched is the "leader" and closing it closes them all. Every
window is a self-contained cube (its own scramble, change its solver with `s`), but the view
is **synchronised**: orbit, zoom (`shift`+â†‘/â†“ or wheel), `x`-ray, `space` unfold and the `m`
move list all mirror across the windows, and `r` re-scrambles every window at once. So you can
fan out a row of windows, drive the camera from any one of them, and give each a different
solver to compare side by side.

Because the windows are separate OS processes, the built-in recorder (which captures one
window) can't film this â€” the clip below is a screen recording.

![multi-window](https://raw.githubusercontent.com/danielriddell21/rubix/trunk/docs/demos/multi-window.gif)

### Recording note
The single-window grid still exists for the GIF recorder (`just demos`): with `--record`,
`+`/`-` grow/shrink an in-window grid and `tab` focuses a cell (single-process, so the
per-keybind demos above stay reproducible). That recorded grid looks like this:

![compare grid (recorder)](https://raw.githubusercontent.com/danielriddell21/rubix/trunk/docs/demos/compare.gif)
