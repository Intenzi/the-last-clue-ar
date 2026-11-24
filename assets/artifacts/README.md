# Artifact images (optional)

This folder is intentionally empty. The game runs without any files here: the
inspection card falls back to the styled case-file placeholder, and
`CLUE_DISPLAY_MODE = 'photo'` falls back to the authored 3D model.

Drop **square** images here with these exact filenames:

| File | Clue |
| --- | --- |
| `watch.png` | Broken Watch |
| `glass.png` | Broken Glass |
| `letter.png` | Threatening Letter |
| `footprint.png` | Muddy Footprint |
| `paperweight.png` | Brass Paperweight |

## Format

- **1024 × 1024 PNG** (square; any power-of-two square size works)
- Transparent **or** dark background — the inspection card is sepia/amber, so
  transparent art composites cleanest
- Keep the subject centred; the AR billboard crops nothing but scales to fit the
  brass frame

## Where they are used

1. The evidence inspection card (`reinspect` on a collected slot) shows the PNG
   in a large artifact area.
2. When `CLUE_DISPLAY_MODE = 'photo'` in `index.html`, the AR clue renders the
   same PNG as a framed billboard on the card, with the same adaptive scaling as
   the 3D props.

If a file is missing, the game silently keeps working: placeholder in the card,
3D model in AR.

## Inspection overlay (current behaviour)

Tapping a collected clue (or its inventory slot) now opens a full-screen inspection sheet
with its own self-contained Three.js viewer. The viewer loads the authored asset directly:

- **GLB clues** (`watch`, `glass`, `paperweight`) load the same `.glb` as the AR scene,
  normalise by bounding box, ground it, and idle with a slow auto-rotation; drag to rotate.
- **PNG decals** (`letter`, `footprint`) load the texture into the same viewer; the letter
  gets a tall portrait sheet with an unfurl entrance so it stays readable.

The files in this folder are therefore no longer needed by the inspection sheet. They are
still honoured by `CLUE_DISPLAY_MODE = 'photo'`, which renders framed `artifacts/<id>.png`
billboards in AR and silently falls back to the 3D model when a file is missing.
