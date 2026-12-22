# Mini St. Cloud State

A 3D version of the St. Cloud State University campus that runs in your browser.

**[Explore it here](https://pukarpuri17.github.io/mini-scsu/)**

![The campus from above](images/campus.jpg)

I graduated from SCSU in December 2026 and wanted to try Claude Opus 5.6 on a place I actually know, so I asked it to build my campus.

## What you can do

- **Drone:** drag to orbit, scroll to zoom, W A S D to glide
- **Walk:** explore on foot with a husky, W A S D to move and Shift to run
- **Tour:** sit back and get shown around
- Change the season and the time of day
- Click a building to read about it

It works on phones too, but a computer with a graphics card runs it best.

| Walking the mall | Riverview |
|---|---|
| ![Walking the mall in fall](images/walk.jpg) | ![Riverview](images/riverview.jpg) |

## What is real and what is guessed

- Building outlines, streets, parking lots and paths were traced from OpenStreetMap.
- About 1,000 trees were placed from USGS aerial imagery.
- Building looks were modeled from university photos, some of them from 2006 or older.
- Many doors, the backs of buildings and most heights are estimates.
- Most of the neighborhood around campus is made up.

## Performance

Measured in the browser on my laptop (Intel Iris Xe integrated graphics), in an 860 x 927 window, averaged over 2.5 to 4 seconds.

| Version | Render size | Frames per second |
|---|---|---|
| First version, as it opened (4K on) | 3562 x 3839 | 3.6 |
| First version, 4K off | 860 x 927 | 21.9 |
| Current version, as it opens (4K off) | 860 x 927 | 44 |

The first version drew about 3.7 million triangles a frame, and shadows were redrawn every other frame. The current one uses simpler cars, trees, ground and windows, and redraws shadows only when the view changes. 4K stays off on integrated graphics unless you turn it on.

## See something wrong?

[Open an issue](https://github.com/PukarPuri17/mini-scsu/issues/new) and tell me which building and what to change. A photo you took yourself helps a lot.

## Run it on your computer

```
git clone https://github.com/PukarPuri17/mini-scsu
cd mini-scsu
python -m http.server
```

Then open http://localhost:8000.

## Credits

- Built with [Claude](https://claude.ai) (Opus 5.6) by Anthropic. Claude wrote the code. I directed it and checked it against the real campus.
- Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the ODbL
- Aerial imagery: USGS and USDA NAIP, public domain
- 3D engine: [three.js](https://threejs.org), MIT license

This is an unofficial fan project. It is not affiliated with or endorsed by St. Cloud State University.
