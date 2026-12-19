# Pistol Coach

A training companion for **10 m air pistol**, built as a single web page that runs in any modern phone or desktop browser. No install, no account, no server: your data stays on your device.

![Status](https://img.shields.io/badge/platform-browser-1f5a45) ![No build](https://img.shields.io/badge/build-none-1f5a45) ![Dependencies](https://img.shields.io/badge/dependencies-none%20(MediaPipe%20via%20CDN)-1f5a45)

---

## Features

| Tab | What it does |
|---|---|
| **Timer** | Repeating *prep → hold → rest* sequences with a visual countdown ring, audio cues, and screen wake-lock. Settings are remembered. |
| **Posture** | Camera-based body tracking (MediaPipe Pose) that measures head tilt, body lean, hip tilt, shooting-arm height, free-arm position and shoulder tilt. Compare each recording against a saved reference posture with live level bubbles. |
| **Barrel dot** | Tap a bright sticker on the barrel in the video to track its movement and measure hold area over time. |
| **Call** | Tap where you think each shot hit on a target card; the running total builds as you go. |
| **Log** | Record series scores, group sizes, notes and card photos. Organise entries into folders, see your group-size trend, and compare your called shots against your actual scores. |

### Highlights

- **Works offline after first load** for the timer, call-out and log. Posture tracking needs internet once to download its model.
- **Privacy first:** all sessions, logs and photos are stored in your browser (`localStorage` / IndexedDB). Nothing is uploaded.
- **Backup and restore:** export everything (including photos) to a single JSON file and restore it on another device.
- **Accessible UI:** keyboard focus states, respects *reduced motion* and dark mode, large tap targets.

---

## Getting started

### Use it online

Open the hosted page (GitHub Pages or any static host) on your phone or laptop.

### Run it locally

```bash
git clone https://github.com/RESTOREKONG/pistol-coach.git
cd pistol-coach
python3 -m http.server 8000
```

Then open <http://localhost:8000> in your browser.

> **Camera access requires HTTPS or `localhost`.** Use the local server above, or host the file on HTTPS.

### Deploy to GitHub Pages

1. Go to **Settings → Pages** in the repository.
2. Under *Build and deployment*, choose **Deploy from a branch**, select `main` and `/ (root)`.
3. Your site will be available at `https://restorekong.github.io/pistol-coach/`.

---

## Setting up for best results

1. **Camera:** place the phone on a tripod facing you, with head to hips in view. Use the back camera for better quality, or the front camera for convenience.
2. **Barrel sticker:** attach a small bright sticker (orange, green or pink works best) to the front of the barrel where the camera can see it. Start the camera, then tap the sticker on the video.
3. **Reference:** record a session in your best position and mark it as the reference. Later recordings are compared to it.
4. **Safety:** use only an **unloaded** pistol when using the posture tools.

---

## Project structure

```
pistol-coach/
├── index.html   # The entire app: markup, styles and scripts
├── README.md    # This file
└── LICENSE      # (add your chosen license)
```

The app is intentionally a single file so it is easy to host, copy and audit.

## Tech

- Vanilla HTML, CSS and JavaScript (no framework, no build step)
- [MediaPipe Tasks Vision](https://developers.google.com/mediapipe) for pose detection (loaded from jsDelivr)
- Web APIs: Camera (`getUserMedia`), Web Audio, Speech Synthesis, Screen Wake Lock, IndexedDB

## Browser support

Current versions of Chrome, Edge, Safari (iOS 16.4+ recommended) and Firefox. Camera tracking performs best on a recent phone; use **Faster** tracking quality on older devices.

## Disclaimer

Pistol Coach is a training aid. It does not replace coaching, range safety rules or your national shooting federation's guidance. Always follow firearm safety practices.

## Contributing

Issues and pull requests are welcome. Please keep the app dependency-free apart from the MediaPipe CDN, and keep everything in `index.html` unless there is a strong reason to split it.

## License

Add a license here, for example MIT. See [choosealicense.com](https://choosealicense.com) to pick one.
