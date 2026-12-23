# Elevation viewer

A single web page that shows an AgOpenWeb `elevation.csv` or an old AgOpenGPS `Elevation.txt` as a zoomable, turnable 3D view.

- Dots are the points the tractor recorded (real).
- The coloured grid between them is a guess, drawn only within reach of recorded points.

**Live page:** https://customfordfan.github.io/elevation-viewer/

Or open `index.html` in a browser (no install, works offline), then choose or drop a file.
Drag to turn, right-drag or Shift-drag to slide, wheel or pinch to zoom, double-click to reset.

## Live tractor

The viewer looks for AgOpenWeb on the same computer by itself and connects when it finds it; there is no address to type.
If the browser asks whether the page may reach this device or the local network, allow it.
If AgOpenWeb is closed, the viewer keeps looking. **Disconnect** stops it.

The viewer only watches. AgOpenWeb gives control to a screen that connects while nobody has it, so the viewer
hands control back as soon as it connects. Open AgOpenWeb's own screen first, then the viewer.

Load the field's elevation file so the tractor's position lines up with the map.
