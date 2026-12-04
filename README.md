# christmas-tree-v17.6

A single-file, dependency-free interactive Christmas tree page (Canvas 2D particles).

## Features

- ~3200 glowing particles forming a volumetric cone tree, auto-rotating with drag inertia
- Falling snow, twinkling lights, floating baubles, pulsing star on top
- Click / tap to scatter the tree into a galaxy, click again (or double-click) to gather it back
- Wheel / pinch zoom, mobile-adaptive density and scaling
- Optional synthesized "Jingle Bells" (WebAudio, no external audio files)
- Custom text via URL params

## Usage

Open `index.html` directly, or visit GitHub Pages.

Custom greeting:

```
index.html?text=Happy%20New%20Year&wish=see%20you%20soon
```

Also supports the hash form `#text=...`.

## Interaction

| Action | Effect |
| --- | --- |
| Drag | Rotate the tree (with inertia) |
| Click / tap | Scatter particles, click again to gather |
| Double-click | Gather back immediately |
| Wheel | Zoom |
| 🔔 button | Toggle the built-in melody |

HTML, CSS and JS are all inlined in one file. No build step, no CDN, no network requests.
