# The Market Universe — Experiment 01 / Phase 04.1

An immersive, simulated Indian-market universe for a laptop, phone or projector. Six sector galaxies, 50 illustrative stocks, an original ambient soundtrack, and browser-based hand control. All market values are synthetic; they are not live quotes.

## Run

- GitHub Pages: Settings → Pages → Deploy from a branch → main / (root) → Save. Open the published HTTPS address after deployment.
- Local: run `python -m http.server 8000` from this repository and open `http://localhost:8000`.
- Camera use requires permission and a secure browsing context (HTTPS or localhost). The hand model and matching WebAssembly files are downloaded on demand; an internet connection is needed for initial camera use. No camera frames are uploaded by the app.

## Controls

| Input | Action |
| --- | --- |
| Point index finger and hold target ~0.7 seconds | Select |
| Thumb–index pinch | Select without waiting |
| Open palm, move sideways / vertically | Orbit / tilt |
| Spread or close two open hands | Zoom |
| Hold a fist ~0.65 seconds | Back |
| Mouse drag / one-finger touchscreen drag | Orbit and tilt |
| Wheel / two-finger pinch | Zoom |
| Arrow keys, + / −, R | Orbit, tilt, zoom, reset angle |
| G, T, M, C, Esc | Hand tracking, tour, sound, cinema, back |

Enable Hand control only when ready; grant camera permission. Show Preview for calibration, choose Easy / Compact / Wide reach, and turn off the preview for projection. Aim-and-hold can be disabled in the hand-control panel. Use a well-lit hand and stand where the camera sees your hands.

For a projector, mirror or duplicate your laptop or phone screen, orient landscape, enable Cinema and (where supported) Fullscreen. A phone is a standalone display-and-camera source when connected via compatible USB-C video/HDMI adapter or screen mirroring. It is not a separate remote controller. A laptop with a webcam facing the presenter is recommended for a reliable POC.

## Implementation

Canvas 2D with 3D perspective projection, depth-separated galaxy positions, continuous orbit, dynamic focal points, and touch navigation. MediaPipe Tasks Vision 0.10.21 loads from jsDelivr, with Google's Hand Landmarker model; inference runs locally (GPU preferred, CPU fallback). The ambient MP3 is bundled in assets. No backend, telemetry or login is required.

Gesture logic, perspective projection, pointer/touch zoom and scenario calculations were checked with simulated inputs. Physical camera inference, browser device compatibility and projector performance require testing on the target hardware.
