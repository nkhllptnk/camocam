# CamoCam

A browser-based camera that finds **camouflaged (hidden) objects** in a live camera feed, a photo or a video file. It keeps working under **haze and low light**. It runs fully **on the device**: no server, no installation, and no image leaves the phone or laptop.

**Live app:** https://nkhllptnk.github.io/camocam/

---

## Features

| | |
|---|---|
| **Views** | **NORMAL** (detection off), **ALERT** (scene dimmed, hidden objects shown bright with a red outline, numbered box and confidence), **MASK** (black scene, hidden objects in white) |
| **Capture** | **PHOTO** saves the current view as PNG. **VIDEO** records the current view as MP4, or WebM where MP4 recording is not supported. |
| **Inputs** | Live camera (front or back), photo file, video file (plays in a loop with live detection) |
| **Detectors** | **Balanced** (default), **Hidden objects only**, or **Sensitive**, switchable at runtime |
| **Settings** | Confidence threshold, smoothing between frames, simulated haze (transmission t = 0.3 to 1.0), simulated low light |
| **Status line** | Source, detections per second, milliseconds per detection, and the compute backend (GPU or CPU) |

---

## How it works

```
camera / file frame
  → resize to 256 × 256, ImageNet normalisation
  → (optional) synthetic haze / low light
  → U-Net segmentation model (ONNX Runtime Web)
  → per-pixel probability → temporal smoothing (exponential moving average, live input only)
  → threshold 0.5 → connected components (8-connectivity)
  → keep regions ≥ 0.5 % of the frame with mean confidence ≥ the threshold
  → render ALERT / MASK overlay on a canvas
```

- **Inference:** ONNX Runtime Web 1.31.1, loaded from the jsDelivr CDN. It uses **WebGPU** when the device supports it and falls back to **WebAssembly (SIMD)**.
- **Multi-threading:** `coi-serviceworker.js` enables cross-origin isolation on static hosting, so WebAssembly can use up to 4 CPU threads.
- **Detection runs asynchronously:** the video is drawn at display rate, and the overlay updates whenever a detection finishes.
- **Recording:** `canvas.captureStream(30)` feeds `MediaRecorder`. Recordings include a caption with the mode, object count and time.

### Synthetic degradations (same formulas as in training)
- Haze: `I = J·t + A·(1 − t)`, with `A = 230`. Here `J` is the clear image and `t` is the transmission (1 = clear).
- Low light: gamma 2.0, gain 0.5, Gaussian noise σ = 0.02.

---

## Models

All three detectors are a **U-Net with an EfficientNet-B0 encoder** (6.25 M parameters). They take a `1 × 3 × 256 × 256` float32 input and output `1 × 1 × 256 × 256` logits. Each is stored as **fp16 ONNX (11.8 MB)** with float32 inputs and outputs. Choose one in ⚙ → Detector.

| File | Detector | Trained on |
|---|---|---|
| `model.onnx` | **Balanced** (default) | 2,890 COD10K camouflage images + 1,033 COD10K **empty-background** images with empty masks |
| `model_hidden.onnx` | **Hidden objects only** | 2,890 camouflage images + 2,660 COD10K non-camouflage images (empty backgrounds **and** clearly visible animals) with empty masks |
| `model_sensitive.onnx` | **Sensitive** | 2,890 camouflage images only |

**Common training setup:**
- ImageNet-pretrained encoder, AdamW (learning rate 3e-4), cosine schedule, 40 epochs, batch 16, mixed precision.
- Augmentation: random zoom-crop, horizontal flip, and synthetic haze / low light.
- Loss: BCE on every image, plus Dice on images that contain an object.
- Checkpoint selected by validation IoU on a fixed clean / haze / low-light mix.

### Measured performance
All numbers are means of 3 training runs (the shipped models come from run 0). Detection uses the app's own rule: threshold 0.5 and a region of at least 0.5% of the frame. Heavy haze means t = 0.3. NC4K and CAMO were **never used in training**.

| | Balanced | Hidden objects only | Sensitive |
|---|---|---|---|
| False alarms on **empty scenes** (784 COD10K background images), clean / heavy haze | **15.3 % / 17.8 %** | 18.8 % / 22.4 % | 45.8 % / 51.1 % |
| Alarms on **clearly visible, non-camouflaged animals** (1,190 images) | 96.1 % | **14.3 %** | 99.0 % |
| Hidden object detected (2,026 COD10K camouflage images), clean / heavy haze | 93.5 % / 90.9 % | 94.1 % / 92.9 % | **96.1 % / 95.2 %** |
| IoU on COD10K, clean / heavy haze | 0.514 / 0.474 | 0.497 / 0.465 | **0.527 / 0.486** |
| NC4K (4,121 images): IoU / detected | 0.604 / 96.6 % | 0.526 / 89.8 % | **0.621 / 98.5 %** |
| CAMO (250 images): IoU / detected | 0.427 / 84.9 % | 0.404 / 82.8 % | **0.455 / 93.7 %** |

**How to choose:**
- **Balanced** cuts false alarms on empty scenes to about a third of Sensitive's, for a small loss of accuracy.
- **Hidden objects only** also ignores animals that are plainly visible, but it misses more objects on unfamiliar data.
- **Sensitive** finds the most, and raises the most false alarms.

### Speed
Speed depends on the device and the browser, and the app shows it live. As a reference measured during development, one detection took about 150–250 ms with WebAssembly on a 2-core cloud CPU.

---

## Limitations
- **An alarm is a hint, not proof.** Even the Balanced detector raises a false alarm on about 1 in 6 empty scenes. Use it as a screening aid and have a person confirm detections.
- **Visible animals:** Balanced and Sensitive also report animals that are in plain view. Hidden objects only suppresses them, at the cost of more misses.
- **Limited training data.** COD10K is mostly animals in natural scenes. Other kinds of camouflage (people, vehicles, man-made patterns) are less well covered.
- **Haze and low light were tested synthetically.** Real fog changes with depth and is not uniform.
- **Low input resolution:** 256 × 256 input, so very small objects may be missed and outlines are coarse.
- **No separation of touching objects.** Objects that touch merge into one region.
- **int8 quantization is not used.** On a 300-image test it reduced heavy-haze IoU from 0.51 to 0.21–0.26.

---

## Run locally
The page must be served over **http://localhost** or **https**. Browsers only allow camera access in a secure context. The runtime is loaded from a CDN, so an internet connection is needed.

```bash
python -m http.server 8000
# open http://localhost:8000
```

On the first load, the page reloads itself once to enable multi-threading.

### URL options
| Option | Effect |
|---|---|
| `?model=file.onnx` | load another compatible model |
| `?wasm` | force the CPU (WebAssembly) backend |
| `?ort=<url>/` | load ONNX Runtime Web from another location |

Any segmentation model with the same input and output format works.

## Deploy
The site is static and can be hosted on any https host. For GitHub Pages: upload all files to the repository root, then go to **Settings → Pages → Deploy from a branch → main / (root)**.

## Files
| File | Purpose |
|---|---|
| `index.html` | the application (HTML, CSS and JavaScript in one file) |
| `coi-serviceworker.js` | cross-origin isolation for multi-threaded WebAssembly |
| `model.onnx`, `model_hidden.onnx`, `model_sensitive.onnx` | detectors |

## Third-party components
- [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) (MIT License), loaded from jsDelivr
- [coi-serviceworker](https://github.com/gzuidhof/coi-serviceworker) v0.1.7 (MIT License), Guido Zuidhof and contributors
- Models trained on the [COD10K](https://github.com/DengPingFan/SINet) dataset (Fan et al.). Check the dataset's terms of use before any non-research use.

---

## Author
Built by **Nikhil Patnaik**.
GitHub: [@nkhllptnk](https://github.com/nkhllptnk)
