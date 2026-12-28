# Pegyard

A brick-building sandbox that runs in the browser, made with [three.js](https://threejs.org).

Stack hex-pegged blocks, slabs, ramps and posts on an open yard. Pieces snap to the grid and settle onto whatever is below them. Your build is saved in the browser as you go.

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
| [ and ] | Change color |
| Ctrl+Z / Ctrl+Y | Undo, redo |

**Export** saves a build as JSON and **Import** loads one back. **Photo** saves a PNG.

## Add a piece

Add an entry to `PARTS` in `index.html`. Width and depth are in grid cells, and height is in levels (a standard block is three):

```js
b62: { name: 'Block 6×2', w: 6, d: 2, h: 3 },
```
