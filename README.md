# How a Barcode Reads

Fifty-nine black and white stripes, eleven digits and one lie detector. Make one, scan it, then try to break it.

**Live site:** https://vadym-rogynskyi.github.io/how-barcodes-read/

![Screenshot of How a Barcode Reads](cover.jpg)

## What it does

- Build a working UPC barcode from any eleven digits
- Drag a laser and watch light turn into numbers
- Scratch and smear it until the check digit objects
- Step-by-step decoder
- The beach where it began

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
