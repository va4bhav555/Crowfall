# Crowfall

**A gesture-controlled vanish and return visual effect, powered by your webcam.**

Crowfall is an open-source, browser-based computer-vision experiment. Bring your hands together and a flock of animated crows carries your on-screen silhouette away. Repeat the gesture to return.

> This is an experimental creative-coding project. Camera tracking and segmentation depend on lighting, camera quality, browser support, and network access to the MediaPipe assets.

## Features

- **Gesture interaction** — detects when both hands are brought together.
- **Vanish / return transitions** — switches between visible and hidden states.
- **Animated crow flock** — particles spawn around the detected subject and animate outward or back in.
- **Background capture** — capture an empty frame so the scene can show through the disappearing subject.
- **Hand-point debugging** — visualize tracked hand landmarks when tuning detection.
- **Manual trigger** — use the Space key if gesture detection is unreliable.

## Run locally

The camera API requires a secure context. Use localhost rather than opening the HTML file directly.

1. Clone the repository:

   ```bash
   git clone https://github.com/va4bhav555/Crowfall.git
   cd Crowfall
   ```

2. Start a local web server:

   ```bash
   python -m http.server 8000
   ```

3. Open **http://localhost:8000** in Chrome or Edge.
4. Allow camera access and select **Start camera**.
5. For the cleanest vanish effect, select **Capture background**, then step out of the frame during the five-second countdown.

You can also use another static HTTP server. GitHub Pages serves the project over HTTPS, which supports browser camera access when permission is granted.

## Controls

| Control | Action |
| --- | --- |
| Bring both hands together | Toggle vanish / return |
| Space | Trigger manually |
| B | Capture the empty background |
| D | Toggle hand landmark debug points |

The current gesture detector looks for two detected hands that touch, overlap, or come close together. It also tolerates a brief one-hand detection after both hands were seen together.

## Tips for better tracking

- Keep both hands visible and inside the camera frame.
- Use even lighting and avoid busy backgrounds.
- Hold the gesture briefly; the default hold duration is configured in CFG.
- Press **D** to inspect detected hand landmarks.
- If the hands merge into one detection, use **Space** as a manual fallback.

## How it works

1. The browser requests webcam access with getUserMedia().
2. MediaPipe Hands tracks hand landmarks.
3. MediaPipe Selfie Segmentation estimates the subject mask.
4. Canvas compositing fades the subject and reveals the captured background.
5. Canvas-drawn crow particles animate away from or toward sampled subject positions.

The MediaPipe scripts and model assets are loaded from jsDelivr, so an internet connection is needed when the page loads.

## Tech stack

- HTML5, CSS, and vanilla JavaScript
- Canvas 2D
- MediaPipe Hands
- MediaPipe Selfie Segmentation
- WebRTC camera access (getUserMedia)

## Browser support

Use a recent version of **Google Chrome** or **Microsoft Edge** for the best experience. Camera access requires HTTPS or localhost and explicit permission. The soft-edge blur behavior may differ in Safari.

## Privacy

The page requests camera access to perform hand tracking and segmentation in the browser. The project does not include an application backend or an upload feature. The MediaPipe libraries and model files are fetched from jsDelivr. Review the source and browser permissions before use.

## Project structure

```text
Crowfall/
├── .github/
│   └── workflows/
│       └── pages.yml
├── index.html
├── LICENSE
├── CONTRIBUTING.md
└── README.md
```

## Current limitations

- Gesture recognition can be affected by lighting, occlusion, and camera framing.
- The effect has not been verified across every browser or webcam.
- If background capture is skipped, the revealed area uses a dark fallback.
- Model assets require an internet connection on first load.

## Open source

Crowfall is licensed under the [MIT License](LICENSE). Contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

The MIT license applies to this repository's original code and documentation. Third-party libraries and model assets remain subject to their respective licenses and terms.

## Support the creator

If you enjoy this project and want to support more independent builds, you can do so here:

<p align="center"><a href="https://va4bhav555.github.io/vaibhav-support/"><img src="https://img.shields.io/badge/SUPPORT%20MY%20WORK-Show%20some%20love-F5C451?style=for-the-badge&logo=githubsponsors&logoColor=111827" alt="Support my work" /></a></p>

**[Support my work →](https://va4bhav555.github.io/vaibhav-support/)**

---

Made by [Vaibhav](https://github.com/va4bhav555).
