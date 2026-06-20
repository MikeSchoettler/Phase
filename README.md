# Phase

Paint with video frames. Load a video, extract a sequence of frames in the browser, then drag on the canvas to stamp those frames along your stroke — like a moving collage.

- Frames are extracted and stored entirely **client-side**. No upload, no server.
- Sliders (size, density, rotation) update the existing artwork retroactively.
- Export as PNG with a transparent background.

## Use it

Open the deployed site, load any video, click **Extract**, then drag on the canvas.

## Run locally

It's a single static file. Either:

```bash
open index.html
```

…or serve it (recommended — some browsers restrict file:// for video seeking):

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Browser support

Tested on current Chrome and Safari. Requires a browser that supports `createImageBitmap` and pointer events (anything from the last few years).
