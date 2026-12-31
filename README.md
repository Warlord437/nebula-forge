# Nebula Forge

A design studio website you walk through: a 3D forest with design samples, artwork and a game trailer along the way.

**[Visit the site](https://warlord437.github.io/nebula-forge/)**

![The opening view, a path through a forest under the studio name](docs/hero.jpg)

## What's inside

| | |
| --- | --- |
| ![A 3D stag on the forest path](docs/showroom.jpg) | ![A sketch and finished website compared with a slider](docs/design.jpg) |
| **3D models.** A stag, deer, fox and silk to view up close. | **Design.** UX phone screens and a sketch-to-finished web slider. |
| ![A carousel of artworks](docs/art.jpg) | [![The dragon from Wok of Heaven](trailer.jpg)](https://wok-of-heaven.vercel.app) |
| **Art.** A rotating carousel. | **Game.** The trailer for Wok of Heaven, with a link to play it. |

## Run it locally

No build step. The models load over HTTP, so serve the folder instead of opening the file directly.

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`. An internet connection is needed for three.js and GSAP, which load from jsDelivr.

## Files

| Path | What it holds |
| --- | --- |
| `index.html` | The whole site: markup, styles and script |
| `*.json` | Animal models |
| `trailer.mp4`, `trailer.jpg` | Game trailer and its poster image |
| `docs/` | Screenshots for this page |
| `.github/workflows/` | GitHub Pages deployment |

## Deployment

Pushing to `main` deploys to GitHub Pages.

## Coming soon

Updates, content and resources.

## Credits and licence

Animal models by [Quaternius](https://quaternius.com) (CC0). 3D drawn with [three.js](https://threejs.org) (MIT).

The licence in `LICENSE` covers the code only. The trailer, artwork, designs and studio name are not licensed for reuse.
