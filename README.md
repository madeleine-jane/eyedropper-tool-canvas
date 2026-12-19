# eyedropper-tool-canvas

Wet-on-wet watercolor painting canvas (p5.js) for a touchscreen. The paint color comes from an AS7341 color sensor on a QT Py ESP32-S3, read over Web Serial.

Version: 2026-12-19_1356

## Use

Open the GitHub Pages site in **Chrome or Edge** (Web Serial is needed for the sensor).

- The **menu** on the left is always open: brush type (a list with a sample stroke for each: Watercolor, Solid, Wedge, Splatter), Brush size, the live color as a box filling the rest of the screen with its hex code at the bottom, then (scroll down) Connect sensor, Full screen, and an **Advanced settings** dropdown with the tuning controls (freeze color — works without the sensor for testing, color code and white balance, board settings, color adjustments, watercolor blot, bleed, touch tool, water surface, mixing, canvas, sharpness, frame rate).
- Scroll the menu by swiping anywhere on it; Advanced settings has an empty strip on the right for that. The scroll bar shows only while scrolling. Sliders move when dragged sideways or tapped.
- A big lock over the color rectangle means the color is frozen.
- On a slower computer: Advanced settings → **Sharpness 1.5×** (or 1×), then **Frame rate 30 fps** if it still stutters; Edge detail 2 and Layers per blot 10 help too with little visible change.
- **Clear canvas** (top right).
- Keys: C = clear, F = full screen, S = save PNG.

Brush and advanced settings are remembered by the browser; **Reset sliders** (in Advanced settings → Canvas) goes back to the defaults in `index.html`.
