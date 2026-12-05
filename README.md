# Caliburn Animate

**Deterministic pixel-art sprite animation bench for MIGAWARI.**

Single-file browser app for creating, cleaning, and exporting game sprites. Designed so an AI assistant (Kai) can drive the entire pipeline with files and data instead of clicks.

- Animations as first-class objects (named, own FPS, loop mode, per-frame duration & offsets)
- Native-resolution storage + lossless strip export
- Godot-ready `Export All` → ZIP with horizontal strips + `atlas.json` + verification `report.json`
- Auto Frame Fix (scrub junk, flag only, never invent art)
- Moveset Study Library (archetypes → skeleton timelines with phases)
- Baseline guide, onion skin (off by default), letterbox import, alpha threshold 12
- Fully offline after first load · drag-and-drop · autosave · `window.caliburn` script hooks

## Quick start

1. Clone or download this repo
2. Open `index.html` in any modern browser (Chrome, Safari, Firefox, Edge)
3. Or enable GitHub Pages on the repo and visit the published URL

No build step. No dependencies. No server required.

## Project structure

```
index.html          ← the entire app
README.md
LICENSE
```

## For Kai / automation

- Drop a `project.json` or a ZIP containing `manifest.json` + frame PNGs
- `window.caliburn.loadProject(json)` / `exportAll()` / `getReport()`
- Open with `?project=<url>` for preloading
- Every operation is deterministic

## License

MIT — see [LICENSE](LICENSE)
