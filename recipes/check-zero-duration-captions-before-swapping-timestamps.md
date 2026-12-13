# Check zero-duration captions before swapping timestamps

A cue ending at its start has no display interval. Swapping equal timestamps does nothing. A reversed cue is a different problem, and two positive-duration cues can legitimately overlap.

| Fictional interval | What to check |
| --- | --- |
| 12.500–12.500 | Zero duration. Compare the exported row with the original timeline and intended display span. |
| 12.500–12.300 | Reversed. Find where the endpoints changed before editing. |
| 12.500–12.900 and 12.700–13.100 | Two positive WebVTT cues. Overlap alone doesn't invalidate them. |

1. **Compare before and after export.** Inspect the source edit, native cue, exported file and what the destination admits. Clipping or precision conversion can collapse a positive span: for example, 12.0011 s and 12.0014 s can both be written as 12.001 s. This example doesn't identify the cause of any particular report.
2. **Recover the intended boundaries, not just the row.** If the speech is in the delivered edit, listen and establish its span on that timeline, then repair a copy. If it's outside the cut, document the intended exclusion. If all you have is a point marker or the source cannot be checked, don't invent a caption duration.
3. **Reopen the actual delivery.** Compare intended, imported and visible cues. Check the repaired line and its neighbors. An importer can report success while silently omitting a row; clearer warning text does not restore it.

[WebVTT's timing specification](https://www.w3.org/TR/webvtt1/#webvtt-cue-timings) requires each cue's end to be later than its start and permits overlaps. In [craft-captions issue #8541](https://github.com/storytold/craft-libs/issues/8541) and its [proposed change](https://github.com/storytold/craft-libs/pull/8543), the diagnostic is distinguished from the decision to discard a cue. Neither is a promise of behavior in another SRT or VTT player.

For authorized YouTube material, [TubeText YouTube Fast](https://apify.com/tubetext/youtube-transcript-fast/output-schema) documents optional SRT as draft input. It is not an export validator or a cue-timing repair tool. Reuse reviewed captions when available; a new transcription does not resolve a timestamp change in the exporter. This is a static checklist, not a live compatibility test.
