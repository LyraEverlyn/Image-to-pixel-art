# Image to pixel art (lab)

Turns any picture into **Mini World blocks** and writes the Lua script that builds it in your map.

## How to use

1. Drop an image on the tool, click to choose a file, or paste with `Ctrl+V`.
2. Pick the **size** in blocks (keep aspect ratio is on by default).
3. Choose **Wall** or **Floor** and the direction it faces.
4. Press **Save to project** or **Download .lua**, then run the script in your map.

## Options

| Option | What it does |
|---|---|
| Dithering | Smoother gradients with fewer colors |
| Background color | Fills transparent pixels |
| Chunk size | How many blocks are placed per step |
| Pause per chunk | Wait between steps (20 ticks = 1 second) |

> Big images place many blocks. Start small (32 × 32) and grow from there.

- [x] Works offline, the image never leaves your computer
- [x] English and Vietnamese
- [x] Also opens on its own in any browser (saving into a project needs Studio)
