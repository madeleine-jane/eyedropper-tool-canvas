# eyedropper-tool-canvas

Wet-on-wet watercolor painting canvas (p5.js) for a touchscreen. The paint color comes from an AS7341 color sensor on a QT Py ESP32-S3, read over Web Serial.

Version: 2026-12-17_1951

## Use

Open the GitHub Pages site in **Chrome or Edge** (Web Serial is needed for the sensor).

- **◐** (top left) opens the panel: Reset brush, brush type (a list with a sample stroke for each: Watercolor, Solid, Wedge, Splatter), Brush size, Opacity, Connect sensor, Full screen, White balance, and an **Advanced settings** dropdown with all the tuning controls (freeze color — works without the sensor for testing, color circle size, board settings, color adjustments, watercolor blot, bleed, touch tool, water surface, mixing, canvas, sharpness, frame rate).
- A big lock over the color circle means the color is frozen.
- On a slower computer: Advanced settings → **Sharpness 1.5×** (or 1×), then **Frame rate 30 fps** if it still stutters; Edge detail 2 and Layers per blot 10 help too with little visible change.
- **Clear canvas** (top right).
- Keys: H = panel, C = clear, F = full screen, S = save PNG.

Brush and advanced settings are remembered by the browser; **Reset sliders** (in Advanced settings → Canvas) goes back to the defaults in `index.html`.
