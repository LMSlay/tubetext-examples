# Keep approved captions when only part of a recording changes

A local retake can make one cue stale without invalidating the whole subtitle file. Before you overwrite an approved export, compare which words changed and which unchanged clips merely moved on the timeline.

[CueFrame Studio #50](https://github.com/pyoung213/cueframe-studio/issues/50) asks for edit-aware SRT and WebVTT export, including multiline Unicode and rounding checks. The synthetic acceptance example below is not a CueFrame runtime test or an implemented fix.

## Start with three approved cues

Treat intervals as start-inclusive, end-exclusive for this exercise, and check audio at the boundary in the real project. Cue labels below are your review IDs, not a promise that SRT numbers (or VTT cue identifiers) stay stable across exports.

| Cue | Approved time | Result of equal-length retake from 00:05.000 to 00:08.000 |
| --- | --- | --- |
| A | 00:02.000–00:05.000 | Keep the text and time if the source audio ends cleanly at the boundary. |
| B | 00:05.000–00:07.500 | Mark stale and review against the replacement audio. Don't reuse its approved state. |
| C | 00:09.250–00:11.000 | Keep the approved text and timing; source and timeline are unchanged. |

Now repeat with a replacement that lasts **0.750 seconds longer**. C moves to **00:10.000–00:11.750** if the edit ripples downstream. Preserve the corrected words if the source audio is identical, but verify the new timing. A cue that straddles the edit needs review; don't decide from its start time alone.

1. Save the approved captions and edit map before exporting. Record the old and new clip ranges and which review IDs are stale, preserved or moved.
2. Give C a two-line Unicode payload such as a line saying “Mañana.” followed by “会議は九時。” Reopen both SRT and WebVTT exports and compare the decoded text, line break and times. VTT uses a decimal dot for milliseconds; conventional SRT uses a comma. Compare durations, not string equality across formats. [WebVTT syntax](https://www.w3.org/TR/webvtt1/) treats the cue end as later than its start. If rounding collapses a very short cue to zero length, flag it for correction instead of delivering it as valid.
3. Play across each replacement boundary and seek to C in the delivered revision. Only approve the reviewed cues for that revision. An export can parse cleanly and still carry words from the old take.

TubeText can supply source text and cue times. That does not establish which cues a timeline editor invalidates, moves or keeps approved. When unaffected text is already approved, start with that material instead of transcribing it again.
