# Check TTML cell resolution before converting subtitle layout

A TTML caption can arrive at precisely the right time but in the wrong place. Before changing cue timestamps or retranscribing speech, check the coordinate system that positioned the original text.

## What to inspect

1. Retain the original authorized TTML and the intended media rendition.
2. Record the root container extent and `ttp:cellResolution`. The latter defines columns and rows; TTML1 and TTML2 default to 32 by 15 when the parameter is absent. An explicitly invalid resolution is not the same as a missing attribute.
3. Resolve the applicable region, styles, and units for each cue. A cell is a unit of length, not necessarily a character or square pixel. A horizontal cell measures root width / columns; a vertical cell measures root height / rows.
4. Keep the reading/timing checks separate from the geometry check. Plain SRT text and timestamps cannot faithfully preserve arbitrary TTML region layout, backgrounds, padding, or text styling. If placement carries meaning, retain a layout-capable deliverable and test the actual playback device.

## Synthetic example

Assume a 1920 × 1080 logical-pixel root, explicitly `ttp:cellResolution="40 20"`, and a region whose resolved origin is `2c 15c` with extent `36c 4c`. This example covers a straightforward horizontal-writing region only.

| Measurement | Calculation | Logical pixels |
| --- | --- | --- |
| Horizontal cell | 1920 / 40 | 48 |
| Vertical cell | 1080 / 20 | 54 |
| Left | 2 × 48 | 96 |
| Top | 15 × 54 | 810 |
| Width | 36 × 48 | 1728 |
| Height | 4 × 54 | 216 |
| Right edge | 96 + 1728 | 1824 |
| Bottom edge | 810 + 216 | 1026 |

With the same root but an absent resolution parameter, the default grid gives 60 × 72 logical pixels per cell. The same origin becomes (120, 1080); the same width and height become (2160, 288). That is a substantially different region, potentially outside the root. Do not silently replace an explicit grid with the default or assume clipping and rendering behavior from arithmetic alone.

The original caption's begin/end values of 00:00:05.000 and 00:00:07.000 remain the same in either case. That does not make the positions equivalent.

If the root extent is determined by the processing context, record the actual resolved extent instead of guessing 1920 × 1080. Respect writing direction, source profile, inherited styles and region association. Confirm that captions are visible, that concurrent speakers remain distinguishable, and that labels do not cover essential visual information. Re-run the check on the target player after scaling or conversion.

## Where TubeText fits

[TubeText YouTube Transcript API](https://apify.com/tubetext/youtube-transcript-fast) documents timestamped transcript and optional SRT outputs for supported YouTube inputs. Use these as readable, timed material; the [output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) does not establish reconstruction of original TTML region geometry or arbitrary TTML ingestion. If you already have TTML with required layout, preserve it and verify it with a suitable timed-text workflow. Do not pay for another transcription to repair a layout-only problem. No live Actor, parser, video conversion or player test was performed for this static synthetic example.

References: [W3C TTML1 Third Edition](https://www.w3.org/TR/ttml1/) and [W3C TTML2](https://www.w3.org/TR/ttml2/), cell resolution and root container semantics. Checked 2026-12-29.
