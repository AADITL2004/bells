# Ten Thousand Bells

A digital art installation: a dark gallery of about 1,100 hanging brass bells. Walk, and the room rings. Stand still, and it falls silent.

## Controls

- **Look:** drag
- **Walk:** W A S D, arrow keys, scroll, or click/tap the floor
- **Ring a bell:** click or tap it, or brush the cursor across it

Best with headphones, on a laptop or desktop.

## How it works

- **Sound:** 21 bell sizes, each with its own pitch, tuned to a pentatonic scale. Every tone is synthesized in the browser; there are no recordings.
- **Motion:** the cable, bell and clapper swing separately. A flocking simulation carries the visitor's movement through the room.
- **Image:** real-time 3D with Three.js and custom shaders for the brass, reflections, light beams and lens blur.

## Run it

Everything is in `index.html`, with no build step. Open it in a browser. It needs an internet connection, because Three.js loads from jsDelivr and the typeface from Google Fonts.

## Publish on GitHub Pages

1. Create a repository and upload `index.html` and `README.md` to its top level.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
