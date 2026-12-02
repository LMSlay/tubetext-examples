# Remove caption overlap only when the importer needs it

The [W3C WebVTT draft](https://www.w3.org/TR/webvtt1/) permits overlapping cues. An overlap can represent intentional simultaneous text, so preserve the source. If your destination requires sequential, non-overlapping cues, make a separate presentation copy and document the rule used.

| Fictional cue | Source interval (seconds) | Sequential copy (seconds) |
| --- | --- | --- |
| A | 0.080–7.840 | 0.080–3.760 |
| B | 3.760–5.000 | 3.760–5.000 |
| C | 9.000–10.000 | 9.000–10.000 |

For valid cues in strictly increasing start order, set each copy's end to the earlier of its **original end** and the **next start**. Keep the final cue's original end. Replacing every end with the next start would leave B on screen from 5.000 to 9.000, where the source shows no cue.

1. Keep original cue times, track language and provenance in the source record; do not overwrite them with normalized timings.
2. Treat equal start times, invalid intervals and conflicting parallel tracks as review cases, not as a reason to produce a zero-length cue. If truncating loses needed context, use an importer that supports overlap or review the track manually.
3. Test both invariants on the output: every interval has positive duration and no retained cue is extended into a gap.

The [TubeText YouTube Transcript Actor input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents `aiFallback=false` for a caption-only lookup and an adjacent duplicate-text cleanup that leaves timestamps unchanged. Neither setting performs this timing policy; apply it downstream only if needed. Check the returned language before skipping your own fallback. [Usage pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) still applies; caption-only is not a promise of a free run. TubeText Labs maintains the Actor. This is a fictional fixture, not an Actor run.
