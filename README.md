# AR Filter Cam

A real-time AR camera filter experience built entirely in vanilla JS — no frameworks, no build step, one HTML file.

Draw filter zones directly on your live camera feed using hand gestures. Each zone applies a different visual filter to just that region, like placing a lens over the world.

## Demo

> **[Live Demo →](https://your-username.github.io/multi-filter-cam)**  
> Requires camera access. Best in Chrome/Edge on desktop.

---

## How it works

| Gesture | Action |
|---|---|
| ✊ Pinch + drag | Draw a filter zone |
| ✊ Pinch a zone | Move it |
| ✊✊ Double-pinch a zone | Cycle to next filter |
| 🤲 Both hands pinching | Stretch/shrink zone |
| 👆 Hover × for 0.7s | Delete zone |

Each drawn zone gets a **randomly assigned filter**. Double-pinch to cycle through all 17.

---

## Filters

| Filter | Effect |
|---|---|
| Cyberpunk | High contrast cyan/magenta |
| Vaporwave | Dreamy pink/purple palette |
| Noir | High contrast black & white |
| Retro VHS | Warm tones, grain, scanlines |
| Sketch | Sobel edge detection |
| Matrix | Green scanline glow |
| Sepia | Classic warm tone |
| Glitch | RGB channel shift |
| Thermal | Full heat map palette |
| Pixel | 12px block pixelation |
| Neon | Dark bg with glowing edges |
| Hologram | Cyan edge glow + scanlines |
| Dreamy | Soft blur with pastel lift |
| Duotone | Purple → pink gradient map |
| Infrared | False color heat |
| X-Ray | Inverted with blue-white bone detail |

---

## Tech

- **MediaPipe Hands** — 21-landmark hand tracking, up to 2 hands simultaneously
- **Canvas 2D API** — all rendering composited on a single canvas per frame
- **getUserMedia** — live camera capture
- **Pixel manipulation** — all filters written from scratch using `ImageData` (no CSS filters, no WebGL)
- **State machine** — `IDLE → DRAWING → MOVING → TWO_HAND_RESIZE` with double-pinch detection

No npm. No bundler. No dependencies installed locally.

---

## Run locally

```bash
npx serve .
# open http://localhost:3000
```

Or just open `index.html` directly in Chrome (camera permissions required).

---

## Deploy to GitHub Pages

1. Push to GitHub
2. Go to **Settings → Pages → Source: main branch / root**
3. Done — live at `https://your-username.github.io/multi-filter-cam`
