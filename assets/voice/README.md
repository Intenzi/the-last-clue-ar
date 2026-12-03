# Voice-over assets

The nine intro lines are recorded and converted to MP3 here (`intro_01` … `intro_09`).
The clue, deduction and outcome lines are still unrecorded: record them and drop them
here with the exact filenames below and they play automatically, no code change.

Any line without a file falls back to the on-screen subtitle bar for a
reading-duration estimate. Missing files never throw or stall play.

Source recordings were `m4a`; convert with
`ffmpeg -i in.m4a -ac 1 -ar 44100 -b:a 128k out.mp3`.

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

## Phone-call intro (new)

The opening is a two-hander phone call between the Chief Inspector and the detective,
one line at a time; the mission card follows. Each line maps 1:1 to a manifest key, and
the whole sequence degrades to the on-screen dialogue plate when a file is absent.

| File | Manifest key | Script |
| --- | --- | --- |
| `intro_01.mp3` | `intro_01` | "Detective, we need you on a case. Richard Hale has been found dead at his residence." |
| `intro_02.mp3` | `intro_02` | "What happened?" |
| `intro_03.mp3` | `intro_03` | "Suspected murder. No signs of forced entry, no witnesses, and the murder weapon is missing." |
| `intro_04.mp3` | `intro_04` | "What do we know so far?" |
| `intro_05.mp3` | `intro_05` | "Not much. But we have found some unusual objects at the crime scene. I need you to investigate." |
| `intro_06.mp3` | `intro_06` | "What is my assignment?" |
| `intro_07.mp3` | `intro_07` | "Search the room. Find all five clues, examine the evidence, and identify the murder weapon." |
| `intro_08.mp3` | `intro_08` | "And if I fail?" |
| `intro_09.mp3` | `intro_09` | "Then the killer gets away." |

The Chief Inspector is the left portrait (`chief_cut.png`); the detective is the right
portrait (`detective_cut.png`). Record the two roles with distinct voices.

## Opening beds

| File | Manifest key | Used as |
| --- | --- | --- |
| `rain.mp3` | `rain` | Looped at low volume under the intro dialogue (missing = silent). |
| `phone_ring.mp3` | `phone_ring` | Played once when the intro opens (missing = silent). |

Both are started on the **Begin Investigation** tap, so iOS allows playback. The rain bed
stops when the intro ends (or is skipped) and hands over to `ambience.mp3` for the hunt.
Skipping the intro stops the ring, the current line, and the subtitle timer cleanly.
