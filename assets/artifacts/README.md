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
