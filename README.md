# eyedropper-tool-canvas

Wet-on-wet watercolor painting canvas (p5.js) for a touchscreen. The paint color comes from an AS7341 color sensor on a QT Py ESP32-S3, read over Web Serial.

Version: 2026-12-17_1024

## Use

Open the GitHub Pages site in **Chrome or Edge** (Web Serial is needed for the sensor).

- **◐** (top left) opens the panel: Reset brush, brush type (Wash, Detail, Dry brush, Splatter), Brush size, Opacity, Color circle size, Connect sensor, Full screen, White balance.
- **Clear canvas** (top right).
- Keys: H = panel, C = clear, F = full screen, S = save PNG.

The brush settings are remembered by the browser. All other painting settings are fixed in `index.html`.
