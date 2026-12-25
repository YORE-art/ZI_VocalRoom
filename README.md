# ZI VocalRoom 0.4 — Professional web recorder

Static HTML/Web Audio application; no Node.js build step, backend, media upload or bundled music.
Open via HTTPS (or localhost during development) in a current desktop Chrome or Edge.
The browser can't directly access an ASIO bus; use a Windows-visible loopback or virtual stereo capture input.

## Setup
1. Keep the DAW's ASIO monitor path to your headphones. Configure MiniFuse Control Center / a virtual cable to expose ONLY the processed stereo vocal to Windows as a recording input. Mute dry analogue input and accompaniment in that vocal return. Don't route it back to the DAW.
2. Open site. Click Show audio device names, then select that endpoint and a camera. Preserve L/R. Confirm routing and permission to record selected material.
3. For separate accompaniment choose one approach: an independent authorised capture input, an authorised audio tab (Website > Share authorised audio tab, choose tab and enable Share tab audio), or an authorised local file (Local media > Include ...). A tab's picture is never recorded. External platforms can restrict capture; the app does not download media or bypass protections. Do not mix the same accompaniment into the vocal loopback and the backing track.
4. Connect devices, verify both L/R meters and monitor only from the DAW. Start recording, then Stop. Live mix is captured as original video; two isolated stereo stems are collected on a common AudioContext PCM clock before the recording faders. Mono channels are duplicated for stereo export (not true stereo).
5. Edit mix: change vocal/backing dB, preview the new mix, adjust whole-audio sync in ms as needed. Export mixed video re-records camera footage and adjusted audio in real time; keep the tab active. MP4 depends on browser encoder support (WebM fallback under Auto). For lossless independent tracks click Vocal WAV and Backing WAV (24-bit stereo at context sample rate). Save original video as a fallback.
6. Media and stems are in RAM during this browser session; download before closing. Limit per take is eight minutes; long/high-resolution captures may exhaust browser memory sooner. For repeated takes, reload after saving everything to release memory. No server upload.
7. If your DAW return already includes accompaniment, the app cannot separate the contents. Select two isolated sources to adjust the mix after capture.

## Deploy using GitHub Pages
Create or select the correct VocalRoom repository (NOT ZI Studio or VocalForge). Upload index.html, studio.css, studio.js, remix.js and stem-worklet.js to repository root. Enable Settings > Pages > Deploy from branch > main / (root) if eligible. Use the actual Pages HTTPS URL. No compiler or Windows build is required.
For local development run `python -m http.server 8080` here and open http://localhost:8080. Open the hosted app as a standalone tab to grant permissions.

## Validation / limitations
`node test-logic.cjs` verifies mocked capture lifecycle, duplicate input rejection, separate tab/device/local paths and PCM stem retention; `node test-stems.cjs` verifies actual worklet processing and WAV encoding using synthetic test numbers (no music). These are not real browser hardware/encoder tests. Windows/MiniFuse ASIO coexistence, tab permission, MP4 availability, video re-encode, and long-duration audio/video alignment need real-world checks. Stem buses share a clock, but capture video starts asynchronously and different hardware clocks may drift; the sync slider adjusts global audio offset, not dynamic drift. Review is from start, with interactive balances; no clip-level re-recording replacement, multitrack local project persistence, or advanced DSP editor yet.
