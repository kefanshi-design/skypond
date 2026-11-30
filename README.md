# SKYPOND

Pull a pond out of thin air with your hands. SKYPOND is a camera toy that runs entirely in the browser: hand tracking by MediaPipe, water, silk and goldfish rendered in WebGL.

## Gestures

| Gesture | What happens |
| --- | --- |
| Two index fingers touch, then pull apart | A window of clear water opens between them, with goldfish swimming inside. More room, more fish (at least 2). Drop your hands and it disappears. |
| One index finger swipes | Ripples and sheer colored silk follow your finger, and a school of goldfish circles your fingertip. The longer you swim, the bigger the school. |
| Two fists, held for half a second | Takes a snapshot into the Camera Gallery. |

There's also a camera button in the top right corner for manual snapshots.

## Camera Gallery

- Keeps the latest 10 snapshots. The oldest is removed automatically.
- Download or delete one at a time, or select several to download as a ZIP or delete together.
- Snapshots are stored in your browser (IndexedDB) and are never uploaded.

## Run locally

The camera only works on `https://` or `localhost`:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Best in desktop Chrome or Edge.

## Deploy

Static site, no build step. Connect this repo on Netlify (publish directory `.`) or turn on GitHub Pages for the `main` branch.

## Tech

- [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) `@mediapipe/tasks-vision@0.10.14`, loaded from jsDelivr
- WebGL2 shaders: wave-equation ripples, curl-noise silk advection, water refraction and caustics
- Canvas 2D goldfish with simple steering and flocking
