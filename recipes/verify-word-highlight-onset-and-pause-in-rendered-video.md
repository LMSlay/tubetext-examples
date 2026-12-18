# Verify word highlights on rendered video frames

A subtitle can be on time while its moving highlight starts late, flickers in a pause, or shifts the text. Cue-level SRT timings do not identify when each spoken word begins. Start with an approved word alignment and compare it with the video actually delivered.

[Rushes #410](https://github.com/jordanallenlewis/rushes/issues/410) asks for simultaneous spoken-word and keyword highlights, with the active color taking precedence and no line reflow. This synthetic checklist shows how to check those properties; it is not a Rushes test result or a feature claim.

## A short two-word fixture

Set the first word, “Save”, to begin at **1.023 s**. Its speech ends at **1.180 s**. The second word, “now”, begins at **1.467 s**, and the cue ends at **1.800 s**. Mark “Save” as a keyword too. Keep this one approved text line fixed across exports.

Assuming constant frame rate, time zero at frame zero, and selecting the first frame whose timestamp is at or after 1.023 s, the **planned** first highlighted frame is:

| Output frame rate | Planned zero-based frame for “Save” |
| --- | ---: |
| 24000/1001 | 25 |
| 30000/1001 | 31 |
| 30 | 31 |
| 60 | 62 |

Use actual presentation timestamps for variable-frame-rate video or timelines with an offset. [Aegisub’s ASS tag documentation](https://aegisub.org/docs/latest/ass_tags/) uses centiseconds for karaoke durations. Check format conversion, but measure the viewer-visible transition from the rendered frames rather than assuming the written centiseconds determine what every renderer shows.

1. **Onset:** Inspect the frames on either side of the planned transition. Record the first observed frame for each word and compare with the planned frame at that output's rate. If your requirement is ±1 frame, apply it in frames, not a fixed millisecond tolerance for every rate.
2. **Pause:** Between 1.180 s and the next word, verify that “Save” holds its active color if hold-through-pause is the agreed behavior. Check that the cue clears at its end and that converted highlight events have positive duration.
3. **Overlap and layout:** When “Save” is both the active word and a keyword, confirm the active color wins; after the switch, confirm it returns to the keyword color while “now” becomes active. Compare letter positions and line width across frames so a font-weight or scale change does not masquerade as a color-only highlight.

Plain subtitle text and cue timing from TubeText can serve as source material. They do not establish word-level alignment, color priority, or the rendered result. Validate against the final export without regenerating approved captions just to diagnose a styling issue.
