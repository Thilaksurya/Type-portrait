# Type Portrait

Turn any photo (or your webcam) into a portrait drawn entirely with text characters. It runs in the browser from a single HTML file, with no libraries and no server.

**Live demo:** https://YOUR-USERNAME.github.io/type-portrait/

## Features

- Upload a photo by drag and drop or click, or use the live camera
- Reveal animation: characters grow from tiny dots into the full portrait
- Mouse interaction: characters push away from the cursor and ease back
- Controls for detail, brightness, contrast, character set, invert, mirror and colour
- Save the result as a PNG, or record the animation as a video and share it
- Works with any image size, and shows clear messages instead of a blank screen

## Run it

Open `index.html` in Chrome. That is all. For the camera, use the GitHub Pages link or `localhost`.

## How it works

1. The photo is cropped to a 4:5 frame and shrunk onto a small grid.
2. Each grid cell gets a brightness value: `0.299R + 0.587G + 0.114B`.
3. Brightness picks a character from a ramp, from sparse (`.`) to dense (`@`).
4. Characters are drawn on an HTML canvas. Each one has its own position and velocity, which drives the reveal and the mouse effect.
5. The video export uses `canvas.captureStream()` and `MediaRecorder`.

## Tech

HTML, CSS and vanilla JavaScript (Canvas API, MediaRecorder, Web Share API).

## License

MIT
