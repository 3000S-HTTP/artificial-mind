# Artificial Mind

`index.html` is the entire app. It needs no dependencies or build step. To preview it locally, run `python -m http.server 8000 --bind 127.0.0.1` in this folder and open <http://127.0.0.1:8000>.

The mind grows from a point of light over three seconds. Tap the canvas to skip the opening. Drag to rotate, pinch or scroll to zoom, and tap for a burst. With the canvas focused, use the arrow keys, `+` / `-`, Enter, and Space. Reduced-motion users start paused with the full mind visible and flashes disabled.

The controls fade after four seconds. Move the mouse or tap once to reveal them. The last button toggles fullscreen where supported. On iPhone, use Safari’s **Add to Home Screen** for the standalone view.

After 90 seconds without input or sound, the mind dims and slows. Tap once, press a key or play sound through the selected source to wake it. A waking tap only wakes the mind and reveals the controls. Where supported, the page requests a screen wake lock while awake and visible, and releases it when asleep or hidden.

## Audio

Choose one mode at a time. Tap the selected mode again to turn it off. Audio stays on your device; nothing is recorded or uploaded.

- **Speak** simulates a voice rhythm silently.
- **Mic** uses your microphone on HTTPS or localhost. If you leave it on, the next visit checks permission and restarts capture only if already granted. Tap the canvas to unlock sound analysis if needed.
- **Device** works in supported desktop Chromium browsers. Pick a tab or screen and tick **Share audio**. The browser and OS determine which sources support audio. Only audio is analyzed. Every session needs a new selection.
- **File** plays local audio through your speakers. Choose a browser-supported file such as MP3, WAV or M4A. The file is decoded in memory, so long recordings can exceed mobile memory limits.

**Pause** freezes the animation, pauses file playback and stops live capture. Resume with **Play**. Device sharing must be selected again.

## Motion and sound

At rest the mind breathes slowly. Microphone input draws signals inward. Speak, Device and File send waves outward. When sound stops, faster pulses travel between connected nodes for about two seconds before settling. A tap triggers a shorter burst of the same activity.

Bass expands the core and the surrounding network, mids brighten the connections and accelerate signals, and treble lights individual nodes. Each band follows its own peak and smoothing curve. Speak simulates these changes. If frames drop, the renderer reduces dust, signals, secondary strands and pixel density while retaining all 320 nodes.

## Deploy to Vercel

- **GitHub:** Push this folder as the repository root. Import the repo in Vercel, choose **Other** for Framework Preset, leave Build Command empty, and deploy with the project root as the output directory.
- **CLI:** Run `npx vercel` in this folder and follow the prompts. Use `npx vercel --prod` for production.
