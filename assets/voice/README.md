# Voice-over assets

This folder is intentionally empty of audio. No narration is bundled with the game —
record your own lines and drop them here with the exact filenames below.

The game runs fine with this folder empty: every line falls back to the on-screen
subtitle bar for a reading-duration estimate. Missing files never throw or stall play.

## Format

- **Mono MP3**
- **44.1 kHz sample rate**
- **~128 kbps** constant bitrate
- Normalise peaks around **−3 dBFS**; leave ~200 ms of silence at the head and tail
- Keep each clip close to the script line; long clips hold the subtitle on screen longer

## Expected filenames → manifest keys

| File | Manifest key | Script |
| --- | --- | --- |
| `intro.mp3` | `intro` | "A man has been found dead in his study. Five objects remain. Identify the murder weapon." |
| `clue_watch.mp3` | `clue_watch` | "His watch stopped at twenty-three forty-five." |
| `clue_glass.mp3` | `clue_glass` | "Glass on the floor. There was a struggle." |
| `clue_letter.mp3` | `clue_letter` | "Someone told him to keep quiet. He did not." |
| `clue_footprint.mp3` | `clue_footprint` | "A footprint. Someone else was in this room." |
| `clue_paperweight.mp3` | `clue_paperweight` | "Heavy. Brass. And blood in the seam." |
| `deduction.mp3` | `deduction` | "Name the weapon." |
| `solved.mp3` | `solved` | "The paperweight. Case closed, Detective." |
| `failed.mp3` | `failed` | "That is not the weapon. Look again." |
| `briefing.mp3` | `briefing` | "A man has been found dead in his study. Five objects remain. Scan the evidence cards, examine each clue, and identify the murder weapon before the case goes cold." |
| `confirm.mp3` | `confirm` | "Naming the weapon closes the case. Are you certain, Detective?" |

## Optional ambience

| File | Used as |
| --- | --- |
| `ambience.mp3` | Low-volume looping room tone, started on the **Begin** tap and ducked under every voice line. **MP3 or OGG**, longer loop (30 s+ works well). |

`ambience.mp3` is not part of `VOICE_MANIFEST` — it is a separate looping bed.
If the file is missing, the game simply plays without it (no error, no retry).

## Playback behaviour

- All voice files in `VOICE_MANIFEST` are preloaded once at start with `preload = "auto"`.
- Audio is unlocked on the **Begin Investigation** tap (iOS requires a gesture), then
  `intro` plays; beat two of the briefing plays `briefing`, and the accusation
  confirmation step plays `confirm`.
- Only one voice line plays at a time. Starting a new line stops the previous one.
- While narration plays, the synthesized SFX layer ducks to 30% and returns to 100%
  on `ended` / `pause`. The ambience bed ducks to ~5% with it.
- Every line also drives the subtitle bar from the manifest `text`; if the MP3 is
  missing or unplayable, the subtitle remains for `max(2200, text.length * 55)` ms.
