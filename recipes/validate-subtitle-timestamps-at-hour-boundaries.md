# Validate long subtitle timestamps at hour boundaries

If captions begin failing at one hour despite correct speech text and timing offsets, check the exporter before paying to transcribe the same recording again.

## A real failure mode

[LocalAI issue #14054](https://github.com/mudler/LocalAI/issues/14054), reported on December 20, 2026, describes a formatter placing cumulative minutes in the minute field. The intended 1 hour, 5 minutes, 3.250 seconds became `01:65:03,250`. The report was still in the backlog when reviewed. This is a report about another project, not a finding that TubeText has the defect.

The [WebVTT specification](https://www.w3.org/TR/webvtt/#webvtt-timestamp) limits both minute and second components to 0–59, requires hours when nonzero, and uses a decimal point before the millisecond component. [Library of Congress SRT format description](https://www.loc.gov/preservation/digital/formats/fdd/fdd000569.shtml) illustrates the corresponding SubRip structure with a comma.

## Use the numeric segment as source of truth

Keep the original media version, original numeric offsets, text, and the exported subtitle as separate records. For basic plain-text subtitles generated from authoritative segment data:

1. Validate that the start and duration are finite, nonnegative, and in seconds. Reject a zero-length or negative interval rather than silently inventing timing.
2. Calculate the absolute end from start plus duration before rounding. Convert both absolute endpoints once to integer milliseconds, using a documented rounding policy (for example, nearest millisecond, halves upward).
3. Split each integer value into hours, remainder minutes, remainder seconds, and milliseconds. Never substitute total minutes into the minute component.
4. After rounding, check strict end-after-start and nondecreasing starts. A very short interval can collapse to zero milliseconds; flag it for review rather than creating an invalid cue.
5. Parse the resulting timestamps back to integer milliseconds and compare with the expected endpoints. Inspect the actual cue near the boundary in the target player, and keep the original artifact. This does not verify recognition accuracy or audio synchronization independently.

If you have only a malformed subtitle file, do not automatically normalize excessive minutes: a permissive interpretation of `01:65:03,250` would be 2:05:03.250, one hour later than the intended offset in the issue above. Obtain or verify the canonical timestamps first. A human-readable total-minute label in a transcript is a different format; do not reject it as if it were an SRT cue.

## Fictional time fixtures

| Original seconds | WebVTT timestamp | SRT timestamp |
|---:|---|---|
| 0 | 00:00:00.000 | 00:00:00,000 |
| 3599.999 | 00:59:59.999 | 00:59:59,999 |
| 3599.9995 | 01:00:00.000 | 01:00:00,000 |
| 3600 | 01:00:00.000 | 01:00:00,000 |
| 3903.25 | 01:05:03.250 | 01:05:03,250 |
| 7200 | 02:00:00.000 | 02:00:00,000 |

For 3,903.250 s and a 4.250 s duration, the expected end is 3,907.500 s. This is a simple container-format example, not a timecode frame-rate conversion or proof that any live exporter is correct. Do not reconstruct styling, regions, speaker markup, or other lost information from plain segments.

## TubeText input options

The [Podcast Transcript & Video to Text Actor input specification](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) offers:

- `includeSegments`: an optional array with numeric start and duration in seconds plus text.
- `includeSrt` and `includeVtt`: optional subtitle outputs.
- `maxMinutesPerItem`: allowed range 1–600, default 180. Longer items can be skipped.

All three optional segment/subtitle flags default to false according to the input schema. Request only the needed formats, retain the returned segments when available, and do the formatting verification downstream. A configured duration limit is not a guarantee any source is accessible or the complete audio has been processed. See [current pricing](https://apify.com/tubetext/any-video-podcast-transcript/pricing) before running; reformatting your already saved segments locally is different from another paid transcription request.

Twelve synthetic timestamp boundary, round-trip and invalid-value checks passed on the illustrative formatting logic. No live Actor, LocalAI installation, or player was tested; this is a static guide, not a product regression result.
