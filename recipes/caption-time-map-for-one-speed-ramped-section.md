# Remap captions when only one section changes speed

A fixed subtitle offset works for a pure shift, not for a section played at a different speed. Treat each constant-speed section as a separate mapping from the source to the new cut.

## Worked example

- Source 0–4 seconds stays at 1× and occupies edit time 0–4.
- Source 4–8 seconds plays at 2× and occupies edit time 4–6.
- Source 8 seconds onward returns to 1×, but now starts at edit time 6.

In the middle section, convert a cue time with `edit_time = 4 + (source_time - 4) / 2`. A cue from source 5.000 to 7.000 seconds becomes 4.500 to 5.500. A later source cue from 9.000 to 10.000 becomes 7.000 to 8.000. Applying the middle section's 2× rule to that later cue would be wrong.

For moving pictures, [FFmpeg's current filter documentation source](https://github.com/FFmpeg/FFmpeg/blob/master/doc/filters.texi) describes `setpts` for changing frame presentation timestamps. Changing video or audio timing does not automatically rewrite an external subtitle file.

## Verify the delivered version

- Check one anchor before, one inside and one after the edited section. Listen at each anchor to confirm the audio also follows the edit.
- For a cue crossing a cut or speed boundary, remap the two endpoints on their own sides. If a cut removed words, or the same text would be displayed over the wrong speech, split or re-align the cue rather than just moving its endpoints.
- If the speed changes continuously, use actual timeline markers or align against the finished audio; a single rate can't describe the ramp.
- If the transcript was generated from the final export, it is already on the final clock. Don't apply this mapping again.

This is a synthetic timing example, not a run of an Actor. For a simple fixed placement delay instead, see [shifting standalone narration onto the finished video's clock](narration-offset-after-mix-vs-caption-clock.md).
