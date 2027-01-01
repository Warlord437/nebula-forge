# Nebula Forge

A design studio website you walk through: a 3D forest with design samples, artwork and a game trailer along the way.

**[Visit the site](https://warlord437.github.io/nebula-forge/)**

![The opening view, a path through a forest under the studio name](docs/hero.jpg)

## What's inside

| | |
| --- | --- |
| ![A 3D stag on the forest path](docs/showroom.jpg) | ![A sketch and finished website compared with a slider](docs/design.jpg) |
| **3D models.** A stag, deer, fox and silk to view up close. | **Design.** UX phone screens and a sketch-to-finished web slider. |
| ![A tiger drawn in text characters, in a carousel of ASCII pictures](docs/art.jpg) | [![The dragon from Wok of Heaven](trailer.jpg)](https://wok-of-heaven.vercel.app) |
| **Art.** Six ASCII pictures that turn and move as you scroll. | **Game.** The trailer for Wok of Heaven, with a link to play it. |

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
| `art/` | Source pictures for the ASCII art |
| `trailer.mp4`, `trailer.jpg` | Game trailer and its poster image |
| `docs/` | Screenshots for this page |
| `.github/workflows/` | GitHub Pages deployment |

## Deployment

Pushing to `main` deploys to GitHub Pages.

## Credits and licence

Animal models by [Quaternius](https://quaternius.com) (CC0). 3D drawn with [three.js](https://threejs.org) (MIT).

Pictures behind the ASCII art:

- *The Starry Night*, Vincent van Gogh, 1889
- Tiger: photo by [Mathias Appel](https://www.flickr.com/photos/mathiasappel/54970345349/) (CC0)
- *David*, Michelangelo: photo by Jörg Bittner Unna ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)), cropped
- Cat: photo by Stefan van der Walt (CC0)
- Coffee: photo by Rachel Michetti (CC0)
- Rocket: photo by SpaceX (public domain)

The licence in `LICENSE` covers the code only. The trailer, designs and studio name are not licensed for reuse. The pictures above keep their own terms.
