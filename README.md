# Pegyard

A brick-building sandbox that runs in the browser, made with [three.js](https://threejs.org).

**Play it: https://jtwebguy.github.io/pegyard/**

Stack hex-pegged blocks, slabs and shapes on an open yard. Lay base plates, roads and ponds to grow it, then add objects like a car, a rocket or a windmill. Pieces snap to the grid and settle onto whatever is below them. Your build is saved in the browser as you go.

## Run it

There is no build step. Serve the folder and open it:

```sh
python3 -m http.server 8000
```

Then go to http://localhost:8000. You need an internet connection, because three.js loads from a CDN.

## Controls

| Input | Action |
| --- | --- |
| Click | Use the current tool |
| Right-click | Remove a piece |
| Drag | Orbit the camera |
| Right-drag | Pan |
| Scroll | Zoom |
| R | Rotate the piece |
| B / P / E | Build, paint, erase |
| T | Play: click things to make them move |
| 1 to 5 | Switch parts tab |
| [ and ] | Change color |
| Ctrl+Z / Ctrl+Y | Undo, redo |

**Export** saves a build as JSON and **Import** loads one back. **Photo** saves a PNG.

## Add a piece

Add an entry to `PARTS` in `index.html`. Width and depth are in grid cells, and height is in levels (a standard block is three):

```js
b82: { cat: 'block', name: 'Block 8×2', w: 8, d: 2, h: 3 },
```

For a custom shape, add a drawing function to `SHAPES` and name it in the piece's `make` field.
