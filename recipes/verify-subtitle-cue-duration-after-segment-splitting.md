# Verify subtitle cue duration after segment splitting

Splitting a long transcript by character count can make the text easier to read without making the resulting cue times correct. Check the duration of each cue the delivery file actually contains, not the average duration or the length of its text.

1. **Write down the delivery limits and timing convention.** Use the destination’s minimum, maximum, frame rate or timestamp units, and interpretation of start and end. For example, [Netflix’s general timed-text requirements](https://partnerhelp.netflixstudios.com/hc/en-us/articles/215758617-Timed-Text-Style-Guide-General-Requirements) specify 5/6 second to 7 seconds per subtitle event for that delivery. Those limits are not universal. The examples below treat the end as exclusive and compare the exact fraction, before display rounding.
2. **Check the newly split cues.** Compute end minus start for each, after converting both to the same timebase. Flag missing, reversed or zero-length times separately. Check the cue against the audio and adjacent cues too; passing a duration test is not evidence of alignment.
3. **Re-check the saved delivery file.** Read back the actual exported timestamps or frames. An exporter may round timestamps, quantize to a frame, or use a different convention. Keep the source cue ID or location so a flagged output can be traced.
4. **Review conflicts instead of hiding them.** Do not blindly pad short cues into the next speaker or trim long cues while the line is still being spoken. If no adjustment satisfies duration, alignment and the applicable spacing and reading rules, flag the segment for review. Preserve the original timing and avoid re-transcribing merely to change cue duration.

| Example under the illustrative profile | Result |
| --- | --- |
| 20 frames at exactly 24 fps | 5/6 second; meets the minimum |
| 19 frames at exactly 24 fps | Below the minimum |
| 7.000 seconds | Meets the maximum |
| 7.001 seconds | Above the maximum |
| 0.833 seconds in a millisecond file | Below an exact 5/6-second minimum unless the delivery profile defines another conversion |
| Within limits, but display starts before the wrong speaker finishes | Review alignment; duration alone is not a pass |

[kitokey issue #1708](https://github.com/NapkinStack/kitokey/issues/1708) reports both longer and shorter cues after timing is split by character count. This checklist was checked against 12 synthetic outcomes. The issue was not reproduced, and no media was processed.
