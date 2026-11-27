# Greater Tokyo Interactive Rail Map

An interactive, full-resolution (`2944 × 2004`) monochrome Greater Tokyo railway map covering **119 rail, subway, monorail, and Shinkansen lines**. Every track starts in clean monochrome gray while black station labels remain sharp—hover (desktop) or tap (mobile) any line to illuminate only that line in its true colors along with its name and operator.

**Live Demo:** https://qayiran.github.io/tokyo-rail-map/

## Features

- **Selective-color highlighting for 119 lines** across JR East, JR Central (Tokaido Shinkansen), Tokyo Metro, Toei Subway, Tokyu, Keio, Odakyu, Seibu, Tobu, Keisei, Keikyu, Sotetsu, Yokohama Subway, Monorails, and regional railways.
- **Desktop controls:**
  - Hover any line on the map to highlight it and see its floating name/operator tooltip.
  - Click any line to pin it (compare multiple lines/transfers at once; press `Esc` or `Clear all` to reset).
  - Scroll to zoom smoothly toward the cursor, drag to pan, double-click to zoom in.
- **Mobile & touch support:**
  - Tap any line with generous magnetic hit-detection to highlight it and view its bottom info card (with one-tap `Pin` toggle).
  - Pinch-to-zoom, two-finger pan, single-finger pan, and double-tap to zoom.
  - Slide-up mobile bottom sheet for searching and filtering all 119 lines by operator.
- **Zero frameworks / zero build step:** Pure HTML5 Canvas, vanilla JS, and lossless PNG assets.

## Running Locally

Serve the folder with any static HTTP server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.
