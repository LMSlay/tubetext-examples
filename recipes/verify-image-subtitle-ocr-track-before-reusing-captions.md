# Verify the image subtitle track before reusing its captions

If you already have an authorized bitmap subtitle track, inspect it before commissioning a new transcription. OCR can recover text from the subtitle images, but it can also produce a readable file from the wrong cut, language, or track.

1. **Identify the exact delivery cut.** Record the video version, audio version, duration, subtitle track ID, language, and intended use. In the same language, a forced dialogue or signs-only track can look valid while missing most speech. A full dialogue track may omit sound cues needed in an accessibility track. Check the actual track content; do not infer its role from the filename alone.
2. **Check the input and requested output.** For VobSub, keep the matching index and bitmap files together (normally `.idx` and `.sub`). Verify the selected track and confirm you requested text output with OCR, not a bitmap copy or timing-only export. In the [Subtitle Edit command-line documentation](https://github.com/SubtitleEdit/subtitleedit/blob/main/src/seconv/README.md), `--time-codes-only` skips OCR. A cue count without text cannot pass text delivery.
3. **Compare source images, text, and cut.** Sample early, middle, and late cues, including a name or accented word and a cue after any edit point. Read the source image and compare the OCR wording and timing against the same moment in the delivery video. Preserve intentional sound cues in accessibility captions. Sample checks detect mismatches; they are not a substitute for the full review required by your delivery policy.
4. **Keep recovery scoped.** If coverage is wrong, reselect the source track before processing again. If a few words are misread, correct those cues in a reviewed copy. Mark gaps where the bitmap is missing or unreadable, and transcribe only required missing content when you have permission. Keep the originals and a record of which track and cut were approved.

| What the check finds | What to do |
| --- | --- |
| The `.idx` and `.sub` belong to different exports | Recover the matching authorized pair |
| A few translated signs appear, but the full dialogue is missing | Find the full track; don't treat the signs as a full transcript |
| Timing-only output has valid cue boundaries but empty text | Retain it as timing data, not as captions |
| Text is readable but the late cues drift after an edit | Verify the exact cut or approved timing map before republishing |
| Same cut and purpose; source, text and timing agree in samples | Continue to the required review |

[BYU YVideo issue #688](https://github.com/BYU-ODH/yvideo-py/issues/688) describes a lab workflow request for converting image-based subtitles. This checklist covers validation of already authorized tracks. It does not claim the requested script works or that TubeText extracts or OCRs those formats.
