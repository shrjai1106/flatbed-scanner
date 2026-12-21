# Flatbed scanner

A document scanner that runs entirely in the browser. Add a photo of a page and it:

- finds the page's four corners (you can drag them to adjust)
- flattens the page with a perspective transform
- cleans it up with filters: Magic colour, No shadow, Grayscale, B&W and Lighten, plus brightness, contrast and detail sliders
- collects pages and exports them as JPG or a multi-page PDF

Photos never leave your device. Built with [OpenCV.js](https://docs.opencv.org/4.x/d5/d10/tutorial_js_root.html) and [jsPDF](https://github.com/parallax/jsPDF), both loaded from a CDN.

## Run it

Open `index.html` in a browser, or serve the folder with any static host such as GitHub Pages. The camera button needs HTTPS or localhost.
