# Armadilo QR Generator

A minimalist, browser-based QR code generator. Turn any URL or text into a scannable QR code in one click, then download it as a PNG. Everything runs locally in your browser, so no data is sent to any server.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20App-f97316?style=for-the-badge)](https://tomiarmadilo-dotcom.github.io/armadilo-qr/)

## Features

- Generate a QR code from any URL or plain text.
- One-click PNG download at 512x512 pixels.
- Light and dark theme toggle, with the preference saved in the browser.
- Minimalist interface with an orange accent.
- Fully client-side. No backend, no tracking, no data collection.
- Works on desktop and mobile browsers.
- Input validation with clear messages in Indonesian.

## How to Use

1. Open the live demo or the local `index.html` file in your browser.
2. Type or paste a URL or any text into the input field.
3. Click **Generate** to create the QR code.
4. Click **Unduh PNG** to download the result as a PNG image.
5. Use the sun and moon button in the top right to switch themes.

## Tech Stack

- HTML, CSS, and vanilla JavaScript in a single file.
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) version 1.4.4, loaded from jsDelivr.
- CSS custom properties for theming.
- SVG generation converted to PNG through an HTML canvas.

## Run Locally

No build step is needed.

1. Clone or download this repository.
2. Open `index.html` in any modern browser.

Or serve it with a simple local server:

```bash
python3 -m http.server 8000
