# Keep one WebVTT cue when it crosses two HLS segments

A caption that starts before an HLS segment boundary and ends after it can appear in both segment files. That does not mean the speaker said it twice. The [HLS specification, §3.5](https://www.rfc-editor.org/rfc/rfc8216.html#section-3.5) requires each WebVTT segment to carry the cues that should display during that segment, with their **full** display interval.

### Synthetic transcript check

Assume one language, one subtitle rendition and no discontinuity. The timestamps below are already mapped to the presentation timeline.

| Segment coverage | Cue interval carried | Text |
| --- | --- | --- |
| 0–6 s | 4–8 s | Please wait |
| 6–12 s | 4–8 s | Please wait |
| 6–12 s | 10–11 s | Please wait |

The reading transcript should have **two** rows: 4–8 and 10–11. The 4–8 row appears in two files but keeps its original start and end. A text-only filter loses the genuine 10–11 repeat. Clipping every cue to its segment can instead split 4–8 into two misleading rows.

1. Map each segment's cue times first. Match on the same rendition and discontinuity region; use [the timestamp map check](hls-webvtt-timestamp-map.md) if you have local cue times rather than presentation times.
2. For a flat reading export, look for an exact duplicate with the same mapped start and end, text, and cue details in adjacent segments. Keep the source segment references for audit. If source IDs, relevant placement, text or timing disagree, review or keep separate rather than merging by similarity. Never merge separate tracks or discontinuity regions just because their local clocks and wording match.
3. Keep the original segment files unchanged. The duplicated cue can be correct for streaming playback; this check is for assembly of a reading transcript, not a recipe for stripping cues from an HLS stream. A download or parser error is [not an empty interval](hls-empty-webvtt-segment-vs-fetch-failure.md).

Verified against the synthetic table: three input rows, two distinct cues on the same presentation timeline. No network, real video, or Actor run was used for the fixture.
