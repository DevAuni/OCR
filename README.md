# OCR Scanner

A camera scanner that runs in the browser and reads numbers from whatever you point it at. It uses [Tesseract.js](https://tesseract.projectnaptha.com/), so everything happens on your device and nothing is sent to a server.

You can try it here: https://dev-anik.github.io/OCR/

It opens the camera, cleans up the image a bit to make digits easier to read, and then runs OCR on it. You can tap the screen to focus, and there's a debug panel that shows what the scanner is actually seeing.

To run it yourself, just open `index.html` in a browser. The camera only works over HTTPS or on `localhost`.
