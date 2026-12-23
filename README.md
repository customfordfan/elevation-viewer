# Elevation viewer

A single web page that shows an AgOpenWeb `elevation.csv` or an old AgOpenGPS `Elevation.txt` as a zoomable, turnable 3D view.

- Dots are the points the tractor recorded (real).
- The coloured grid between them is a guess, drawn only within reach of recorded points.

**Live page:** https://customfordfan.github.io/elevation-viewer/

Or open `index.html` in a browser (no install, works offline), then choose or drop a file.
Drag to turn, right-drag or Shift-drag to slide, wheel or pinch to zoom, double-click to reset.

## Live tractor

Press **Connect** to watch the tractor from AgOpenWeb running on the same tablet (`localhost:5174`).
The viewer only listens, like a second screen; it changes nothing in AgOpenWeb.
Load the field's elevation file first so the tractor's position lines up with the map.
