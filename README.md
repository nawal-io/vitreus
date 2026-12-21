# Vitreus — 3D Glass Fracture & Refraction Studio

Interactive 3D shattered glass generator running in the browser with Three.js and custom GLSL refraction shaders. Upload an image or pick a built-in preset, click to move the impact point, tune fracture geometry and glass optics, and export PNG renders without a build step.

## Features

- **Fracture Patterns** — Switch between **Radial** (with adjustable crack rings), **Voronoi**, and **Crystal** shards, plus chaos, explode/spread, 3D shard tilt, and seed randomization.
- **Glass Optics & Lighting** — Adjust IOR refraction, glass thickness, bevel edge size, frost/blur, reflection gloss, crack edge glint, light angle, drop shadow, and tint swatches.
- **Image Input & Presets** — Drag-and-drop or upload PNG, JPG, and WebP images, or start from the `Sunset`, `Aurora`, `Mono`, and `Prism` presets.
- **Viewport Controls** — Click to move the impact origin, drag to tilt in 3D, scroll to zoom, reset the camera, or toggle **Glass Only** overlay mode.
- **Export & Theme** — Export PNG files, copy images to the clipboard (when supported by the browser), and switch between dark and light themes.

## Usage

1. Place `index.html` in the root of your repository.
2. Serve it with any static server (for example `npx serve .` or VS Code Live Server).
3. On GitHub, open **Settings → Pages**, choose the `main` branch and `/ (root)`, then save to publish on GitHub Pages.

## Controls

| Action | Control |
| :--- | :--- |
| Move impact point | Click on the canvas |
| Tilt 3D view | Drag on the canvas |
| Zoom | Scroll wheel |
| Load image | Drag & drop onto the canvas or use **Upload or Drop Image** |

## Stack

- **Three.js (r160)** via ES module CDN
- **HTML, CSS, and JavaScript** (single-file `index.html`)

## License

MIT
