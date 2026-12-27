# Artificial Mind

`index.html` is the entire app. It needs no dependencies or build step. To preview it locally, run `python -m http.server 8000 --bind 127.0.0.1` in this folder and open <http://127.0.0.1:8000>.

Drag to rotate, pinch or scroll to zoom, and tap for a burst. With the canvas focused, use the arrow keys, `+` / `-`, and Enter. **Speak** simulates speech visually. **Mic** reacts to live volume on HTTPS or localhost. Audio stays on the device; turning Mic off, pausing, or leaving the page stops capture. Reduced-motion users start paused.

## Deploy to Vercel

- **GitHub:** Push this folder as the repository root. Import the repo in Vercel, choose **Other** for Framework Preset, leave Build Command empty, and deploy with the project root as the output directory.
- **CLI:** Run `npx vercel` in this folder and follow the prompts. Use `npx vercel --prod` for production.
