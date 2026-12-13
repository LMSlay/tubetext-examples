# Verify short-clip timecodes against the final cut

A transcript can help you find a strong moment. Before you hand off its in/out points, check that the recipient lands on that moment in the video they will actually edit or deliver. The same title on two cuts does not make their timecodes interchangeable.

[FilmColab’s Shorts proposal](https://github.com/kevinmcaleer/filmcolab/issues/442) illustrates why clip ranges carried forward from another cut need review. Its [time rail source](https://github.com/kevinmcaleer/filmcolab/blob/14851027d6835c464aec7b4eba6db688cf0a2cbc/app/static/js/storyboard_detail.js#L2393-L2423) uses planned scene durations; the [review player documentation](https://github.com/kevinmcaleer/filmcolab/blob/14851027d6835c464aec7b4eba6db688cf0a2cbc/docs/features.rst#L694-L725) describes the cut's timecode display separately. A storyboard position is a lead, not evidence that a line was spoken at that point.

## Before sending the clip range

1. **Identify the cut and audio track.** Note the exact media revision and dialogue track or language. Reuse approved timed text only if it belongs to that revision and track. Plain text and script timings can suggest a place to look but cannot support an exact cut point.
2. **Label the clock.** For elapsed offsets, state the units and what zero means. For frame-based timecode, confirm the rational frame rate, drop-frame or non-drop-frame convention, and displayed start code. Check how the receiving tool treats the out-point. Do not paste elapsed seconds into a source timecode field without a verified conversion.
3. **Listen at both boundaries.** Find the intended occurrence, confirm that the phrase and any necessary lead-in or ending are present, and check that the in/out points are within the cut. If the line appears twice, use scene context to disambiguate. If it was removed, leave the anchor unresolved instead of substituting a nearby line.
4. **Check the handoff.** Open the CSV marker or range in the actual receiving tool, then listen and scrub again. If no import was tested, call the range a candidate. Share only the excerpt and track details the recipient is allowed to see.

## Fictional handoff example

| Field | Example |
| --- | --- |
| Cut and track | cut-v3, English dialogue track 2 |
| Playback reference | Elapsed seconds from the first frame of cut-v3 |
| Proposed boundaries | In 68.000 s, out 72.500 s, out-point excluded |
| Audible anchor | “We kept the kiosk open after midnight.” |
| Status | Needs receiving-player check |

If that sentence occurs at 68 seconds in v3 and at 55 seconds in v2, send the v3 range with its revision label. If the recipient's markers expect a sequence timecode or cannot represent the chosen boundary convention, resolve the mismatch before calling the range ready. These are example values, not results from a live editor or integration.
