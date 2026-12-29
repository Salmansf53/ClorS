# ClorS Pro — The Color Studio

A browser-based photo color grading tool. It runs locally in the browser: no account, backend, database, API key or image upload server is required.

## Run locally
Open `index.html` in a modern Chrome, Edge or Firefox browser.

## Publish online for free with GitHub Pages
1. Create a GitHub repository named `ClorS`.
2. Upload `index.html` to the repository root.
3. Go to Settings → Pages.
4. Select Deploy from a branch, branch `main`, folder `/ (root)`, then Save.
5. GitHub Pages will publish a public HTTPS link.

## Features
- Local image import and drag/drop (JPG, PNG, WEBP)
- Exposure, brightness, contrast, highlights, shadows, whites and blacks
- Temperature, tint, saturation, vibrance and hue
- RGB channel balance and three-way color grading wheels
- Selective HSL mixer for red, orange, yellow, green, aqua, blue, purple and magenta
- Tonal curve shaping controls for shadows, midtones and highlights
- Clarity, dehaze, sharpen, fade, grain and vignette
- 14 creative presets and one-click auto enhance
- Undo, redo, reset, before/after comparison, rotate, flip, zoom and fit
- Live RGB histogram
- Save custom looks in browser local storage
- JPG, PNG and WEBP export with quality control
- Keyboard shortcuts: Ctrl/Cmd+Z, Ctrl/Cmd+Y, B compare, O open

## Notes and limitations
All image processing happens on the user's device. Large images can use substantial memory and may be slow on low-end phones. The HSL mixer and tonal controls are practical browser-based grading tools, not a full RAW developer or a complete DaVinci Resolve/Lightroom replacement. True spatial masks, layers, AI reference matching, full 3D LUT pipeline and RAW development are not included.
