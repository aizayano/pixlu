# Pixlu

[![Live Demo](https://img.shields.io/badge/demo-live-ff3b1d?style=flat-square)](https://aizayano.github.io/pixlu/)
[![GitHub stars](https://img.shields.io/github/stars/aizayano/pixlu?style=flat-square&color=f4f4f6)](https://github.com/aizayano/pixlu/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-1a1a20?style=flat-square)](LICENSE)

Convert any image into crisp pixel art directly in your browser. Pure HTML, CSS, and JavaScript—no servers, no uploads, zero dependencies.

[![Pixlu — Browser Pixel Art Studio](og-image.png)](https://aizayano.github.io/pixlu/)

## Features

- **K-Means Quantization** — Adaptive palette extraction (4–128 colors) with perceptual weighting.
- **Dithering** — None, Ordered (8×8 Bayer matrix), or Floyd-Steinberg error diffusion.
- **Pixel Styles** — Square, Square + Grid, Rounded, or Circle Dots.
- **Fine Controls** — Pixel size (`3–24px`), output width (`128–1024px`), contrast, and saturation.
- **Presets** — One-click **8-Bit**, **Lo-Fi**, **16-Bit**, and **Vibrant** looks.
- **Compare & Export** — Split slider, Original peek, clickable `#HEX` palette swatches, native PNG, and 4× upscaled PNG export.
- **Flexible Input** — Drag & drop, file picker, paste (`Ctrl+V`), or load the built-in sample.

## Privacy

All image processing runs client-side in your browser via HTML5 Canvas—no images ever leave your device. Basic, cookie-free page views are measured with Cloudflare Web Analytics.

## Run Locally

Open `index.html` in any modern browser, or run:

```bash
npx serve .
```

## License

[MIT](LICENSE) © 2026 [Aizayano](https://github.com/aizayano)
