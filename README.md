# The Market Universe — Experiment 01 / Phase 06

An immersive, simulated Indian-market universe for a laptop, phone or projector. Six sector galaxies, 50 illustrative stocks, an original ambient soundtrack, browser-based hand and voice control, and interactive synthetic stock histories. All market values are synthetic; they are not live quotes.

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
| G, V, T, M, C, Esc | Hand tracking, voice control, tour, sound, cinema, back |

Enable Hand control only when ready; grant camera permission. Show Preview for calibration, choose Easy / Compact / Wide reach, and turn off the preview for projection. Aim-and-hold can be disabled in the hand-control panel. Use a well-lit hand and stand where the camera sees your hands.

For a projector, mirror or duplicate your laptop or phone screen, orient landscape, enable Cinema and (where supported) Fullscreen. A phone is a standalone display-and-camera source when connected via compatible USB-C video/HDMI adapter or screen mirroring. It is not a separate remote controller. A laptop with a webcam facing the presenter is recommended for a reliable POC.

## Voice control (Phase 05)

Choose **Explore with voice** on the opening screen, or **Voice control** in the header. Allow microphone access. Supported browsers listen for one phrase at a time and automatically resume after the response; the app pauses recognition while speaking and reduces ambient sound. Microphone access is opt-in. Stop it from the voice panel, press V, or say “stop listening.” The camera can be enabled separately.

Example English commands:

- “Show me the banking sector”, “Show IT sector”, “Show me Reliance”, “Find HDFC Bank”.
- “Tell me about this” — point at a visible target or select an example stock/sector.
- “Show today's top gainers”, “Show top losers”, “Compare TCS and Infosys” — highlights simulated results, with selectable rows.
- “Zoom in”, “Zoom out”, “Rotate left”, “Rotate right”, “Tilt up”, “Reset view”.
- “Go back”, “All market”, “Start tour”, “Stop tour”, “Cinema mode”, “Exit cinema”, “Stop listening”.

Try Chrome on HTTPS with an enabled microphone and internet connection. Browser support and speech recognition availability vary; the browser may process microphone audio on its own service. This app does not store audio or transcripts. If speech is unsupported or permission is denied, type commands in the same panel. Spoken responses can be disabled. Live/historical data are not connected; rankings and comparisons are synthetic. The feature uses finite command patterns, not a general AI conversation model.

## Time Journey (Phase 06)

Select a stock and choose **Explore price history**, using a mouse, touch, the gesture cursor or the voice command “show history.” Each of the 50 example stocks has a deterministic, invented monthly index series (January 2016 through December 2026); this is not historic market data. Every selected range rebases the stock and optional comparison to 100 at its first month, and shows the synthetic percentage change to the selected month. The benchmark is illustrative, not an actual Nifty 50 series. The series are independent of the session scenario control.

- **Point/sweep** left or right to move through the months; pinch to hold a point, then move the hand intentionally to resume.
- **Spread two open hands** to zoom into a smaller date range; bring hands closer to zoom out.
- **Hold a fist** to return to the selected stock.
- Drag the chart, move the timeline slider, or use arrow keys and 1Y / 3Y / 5Y / 10Y / All range buttons.
- Say “Take me to 2020”, “show me the last five years”, “compare with Infosys”, “compare with benchmark”, “zoom in”, “hold this month”, or “back to stock”. The app confirms that actual Nifty 50 data is unavailable if asked for it.
- Use the comparison selector to overlay one additional synthetic series. High and low month labels describe only the illustrative dataset; no invented historical events are presented as fact.

Cinema mode and the webcam/microphone controls remain available. A real-data release will require an authorized historical data source, listing-date and corporate-action handling, and verified market/company events before presenting factual history.

## Implementation

Canvas 2D with 3D perspective projection, depth-separated galaxy positions, continuous orbit, dynamic focal points, and touch navigation. MediaPipe Tasks Vision 0.10.21 loads from jsDelivr, with Google's Hand Landmarker model; inference runs locally (GPU preferred, CPU fallback). The ambient MP3 is bundled in assets. No backend, telemetry or login is required.

Gesture logic, perspective projection, pointer/touch zoom and scenario calculations were checked with simulated inputs. Physical camera inference, browser device compatibility and projector performance require testing on the target hardware.

Phase 05 command routing and speech lifecycle were tested with simulated browser events in a JavaScript harness; live microphone, browser rendering and recognition accuracy still require testing on the target device.


Phase 06 timeline calculations, chart markup, range and date selection, voice command routing, point/pinch/two-hand/fist gesture state logic, and return navigation were checked against mocked inputs in a JavaScript harness. Actual camera/microphone performance, rendered layout and projector testing are pending.
