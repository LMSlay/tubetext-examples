# Verify subtitle import precision without overwriting an approved script

A subtitle editor can show two start times as `1:04.5` even though the source starts are eight milliseconds apart. Check saved values before deciding the import trimmed precision. Test the import on a copy rather than against the only approved script.

[Coilbox #6273](https://github.com/tomjn/coilbox/issues/6273) requests this behavior for a mission voiceover editor: preserve caption precision until the start field is edited, preview imported speakers and cues, confirm replacement, and leave the script alone if the file contains no cues. The example below is an acceptance checklist, not a test of that editor.

## Build a disposable import pair

Create one SRT and one WebVTT fixture with the same two cues, each with a distinct text label, under an authorized test project:

| Cue | Source start | Source end | Example display rounded to a tenth |
| --- | --- | --- | --- |
| A | 00:01:04.541 | 00:01:04.546 | 1:04.5 |
| B | 00:01:04.549 | 00:01:04.580 | 1:04.5 |

Use comma milliseconds in conventional SRT and decimal points in [WebVTT](https://www.w3.org/TR/webvtt1/). The very short A cue is a precision probe, not a caption readability recommendation. Round for the display only. Cues with the same formatted start should not collapse into one row.

1. **Check the import preview and cancel once.** Note the count and proposed new cast names. Test casing/whitespace variants of a known cast name only in a format and labeling convention the importer supports. Decline replacement, then verify both the existing script and cast stayed intact.
2. **Accept on a disposable copy and save without editing start fields.** Reopen the script and inspect exact stored values or a lossless export if one is available. All four time values and both cue texts should match. If only a rounded field is available, mark precision unverified rather than claiming the UI proved it.
3. **Edit one start deliberately.** For example, set A to `1:04.4`. Verify that only the field you changed uses the new value, B still begins at 64.549 s, and A still ends after it starts.
4. **Try a cue-less file.** Check that the refusal leaves the approved script and cast untouched. Do not erase the destination just to make the import pass.

Import success does not establish that captions appear in the player's final presentation. Check that separately on the delivered voiceover. TubeText can provide authorized source caption text and timing; it does not demonstrate importer precision or cast matching.
