# Measure how much subtitle time OCR missed

Adding the lengths of OCR detections can hide blind spots when detections overlap or repeat. Compare against reference cues reviewed against the **same video revision** instead. [WebVTT](https://www.w3.org/TR/webvtt/#webvtt-cue-timings) stores timed cue ranges and allows overlap for subtitles; an overlap is not automatically a duplicate.

## Count unique milliseconds per reference cue

1. Use a reviewed subtitle or on-screen-text reference with a known track or region. Keep both sources on the same clock. Where possible, distinguish simultaneous cues (for example, two languages or a title over a lower third) before matching; a different line shown at the same time isn't evidence that the target line was detected.
2. For each reference interval `[start, end)`, intersect the candidate intervals with it. Ignore intersections of zero length. Sort and merge touching or overlapping pieces, then subtract their total length from the reference duration. Keep the gap locations as well as their total duration.
3. Report fully missed and partially missed cues separately. No detections in a **completed** check means the eligible reference was missed. If timed detections, the original media, or the correct time origin are unavailable, mark the check **not measured** instead. Invalid intervals and empty reference tracks are not a 100% pass.
4. Keep text correctness separate. Full timing coverage can still hide a mistranscribed name, a wrong language, or text from another region. Summing across overlapping reference cues is a cue-weighted measure, not wall-clock minutes. For wall-clock reporting, take a separate union of the relevant gap intervals and label that definition.

## Synthetic spot checks

| Reference | Candidate ranges in ms | Result |
| --- | --- | --- |
| `[1000,3000)` | `[800,1700), [1900,2600), [2400,3200)` | Missed 200 ms at `[1700,1900)` |
| `[1000,3000)` | `[1000,1800), [1000,1800)` | Missed 1,200 ms; duplicate adds no coverage |
| `[1000,3000)` | `[200,1000), [3000,4100)` | Fully missed; touching the reference boundary doesn't count |
| `[1000,3000)` | `[500,1900), [1900,3200)` | No time missed; review text separately |
| `[1000,3000)` | No timed data supplied | Not measured |

Related public example: [lateralus-lang #2305](https://github.com/bad-antics/lateralus-lang/issues/2305). This guide does not use the reporter's code or implement the bounty. If you use [TubeText Reels Transcript's on-screen text output](https://apify.com/tubetext/instagram-reels-transcript/output-schema), check that your source really contains detection intervals before using this method. Plain `onScreenText` alone is for text review, not proof of timing, detection coverage, or speech. No Actor or OCR engine was run for this example.
