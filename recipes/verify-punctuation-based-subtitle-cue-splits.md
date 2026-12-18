# Verify subtitle cue splits at punctuation

If a subtitle is too long to read, choose between **wrapping** and **splitting**. Wrapping changes the lines inside one timed cue. Splitting creates two timed cues that appear in sequence. Punctuation can suggest a textual boundary; it doesn't tell you when the next words start.

## Check a single cue first

Start with a synthetic 10–14 second cue: `It cost $3.50. We left early.`

- If both sentences can appear together, wrap after `$3.50.` and keep the original 10–14 second window. Check both lines in the delivery player.
- If the sentences must appear separately, verify the first sentence ends at 11.7 seconds and the second begins at 12.1 seconds before using those boundaries. These times are synthetic. On real footage use matching word-level timings or listen to the exact cut and mark the boundary manually.
- If you only have the original cue times and cannot verify the speech, keep the existing timings and wrap, or mark the split for review. Don't divide four seconds proportionally by the number of characters.

## Compare the exported file with the approved original

1. Keep the exact words and punctuation, including `3.50`, `Dr.`, and full-width marks such as `。`. Don't insert a break inside a decimal merely because it contains a period.
2. Check the new start and end of each split against speech. No cue should start after it ends or introduce an unintended overlap. Don't remove a deliberate overlap elsewhere in the file.
3. Check the last frame of the first cue and the first frame of the second in the destination player. Validate line width and reading time there, not just in the source editor.
4. Keep the original file and the edited file separate. If the same words are still present and timing is the only problem, retrying transcription doesn't verify your split.

The [WebVTT specification](https://www.w3.org/TR/webvtt1/) defines cue timings and permits multiple text lines in a single cue. [Concat #1095](https://github.com/jub0t/Concat/issues/1095) describes the practical request to break up very long subtitles. A [TubeText SRT export](https://apify.com/tubetext/instagram-reels-transcript/input-schema) can be an input for inspection, not proof that timing-based splits or a Concat integration are available. These examples are synthetic; no app or provider was run.
