# Santa is stuck

An animated 3D Christmas diorama in a single HTML file. A very round Santa is stuck head first in a cabin chimney, with his upside-down face in the window below. Pull him out and see what happens.

## Run it

Open `Santa is stuck.html` in a modern browser. There is nothing to install or build.

You need an internet connection (Three.js and the font load from CDNs) and a browser with WebGL.

## How to play

Click or tap anywhere on the scene, or use the button.

1. **Pull harder** 5 times. Santa pops out of the chimney.
2. He crashes down and gets wedged in the front door.
3. **Pull him out** for 5 more lines of complaints.
4. **Start over** resets the scene.

## What's in the scene

- Log cabin, chimney and flying bricks
- Santa with flailing legs and arms
- A snowman holding an "I SAW NOTHING" sign
- Reindeer, elves, a penguin with a camera, a sleigh, presents, pine trees and a decorated tree
- Falling snow, sparkles, string lights and a moon
- Depth of field, bloom and color grading

All models and textures are generated in code, so there are no image or model files.

## Built with

- HTML, CSS and JavaScript
- [Three.js](https://threejs.org/) r128 with its post-processing scripts
- [Luckiest Guy](https://fonts.google.com/specimen/Luckiest+Guy) from Google Fonts

## Customize

| To change | Edit in the script |
|---|---|
| Santa's chimney lines | `lines` |
| Santa's door lines | `doorLines` |
| Pulls needed to pop him out | `++n>=5`, and the `/5` in the button text |
| Colors | the `mat(...)` definitions |
| Bloom strength | the first number after the size in `UnrealBloomPass` |

## Known limitation

With reduced motion turned on, only the falling snow stops. The camera sway and character animations keep running.
