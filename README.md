# CamoCam: a camera that finds hidden objects (B.Tech major project)

Runs entirely in the browser (ONNX Runtime Web, loaded from the jsDelivr CDN). No server; no picture leaves the device.

| File | What it is |
|---|---|
| index.html | the app |
| coi-serviceworker.js | lets the browser use several CPU threads (MIT licence, Guido Zuidhof) |
| model_sensitive.onnx | detector trained WITHOUT "nothing here" images (finds more, more false alarms), fp16, 11.8 MB |
| model.onnx | (add later) detector trained WITH "nothing here" images (fewer false alarms); becomes the default |

## Use
- NORMAL / ALERT / MASK: detection off / dark scene with red outline / black scene with the object in white.
- PHOTO / VIDEO + the round button: save a picture (PNG) or record a video (MP4 or WebM) of what is on screen.
- Left button: open a photo or a video file. Right button: switch front/back camera, or go back to the live camera.
- Gear: choose the detector, confidence, smoothing, and simulated haze / low light.

## Try it on the laptop (needs internet for the runtime)
In this folder: `python -m http.server 8000`, then open http://localhost:8000 in Chrome or Edge.
The page reloads itself once on first open (that switches on multi-threading).

## Put it online (the phone camera needs https)
1. github.com -> New repository -> name `camocam` -> Public -> Create repository.
2. Click "uploading an existing file" -> drag in ALL files of this folder -> Commit changes.
3. Settings -> Pages -> Build and deployment -> Source: "Deploy from a branch", Branch: main, / (root) -> Save.
4. After 1-2 minutes: https://nkhllptnk.github.io/camocam/
To update later (e.g. add model.onnx): open the repository -> Add file -> Upload files -> Commit. Pages updates by itself.
