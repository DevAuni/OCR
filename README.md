# Camera OCR Scanner

A browser-based scanner that reads numbers and text from the phone or laptop camera. It runs fully on the device with [Tesseract.js](https://tesseract.projectnaptha.com/), so no server or app install is needed.

**Live demo:** https://dev-anik.github.io/OCR/

## Features
- Live camera preview using the `getUserMedia` API
- On-device OCR with Tesseract.js
- Image preprocessing to improve accuracy on digits
- Tap to focus
- Debug panel to inspect what the scanner sees

## How to run
Open `index.html` in a browser, or use the live demo. Camera access needs HTTPS or `localhost`.

## Tech stack
HTML · CSS · JavaScript · Tesseract.js
