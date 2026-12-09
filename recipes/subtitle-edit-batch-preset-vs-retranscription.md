# Clean existing subtitles in Subtitle Edit before paying to transcribe again

If you already have usable SRT or VTT files, start with the files. You do not need new speech recognition just to change delivery format, replace a spelling, or adjust a known offset.

[Subtitle Edit’s Batch Convert documentation](https://github.com/SubtitleEdit/subtitleedit/blob/main/docs/features/batch-convert.md) describes function options and named presets. Review each enabled operation. A preset can combine format conversion with text fixes, duration adjustment, cue merging, and other changes. A preset with the word “cleanup” in its name does not guarantee that timings stay fixed.

| Problem | First pass |
| --- | --- |
| The upload tool needs a different subtitle format | Convert to a separate output folder with only the format change. Check whether visual styling, positioning, or inline tags survived. |
| A recurring phrase is misspelled | Try the narrowly scoped correction on a few copies first; compare the original words and accessibility labels. |
| A brief cue was removed or two cues merged | Check the preset for deletion, duration, and merge rules. Treat the result as an edited timeline, not a format-only export. |
| Actual speech is missing or the text aligns to a different edit | Correct the source media selection and check the affected span. Consider re-transcription only if an adequate aligned source is unavailable. |

**Synthetic test:** Three clips have 10, 12, and 18 cues. For a format-only pass, compare cue counts and the start/end pairs near the beginning, middle and end. Preserve the originals separately. If the 12-cue file produces 11 cues after your preset, inspect what it merged or removed before applying it to the whole batch. Open sample outputs in the destination player; parsing successfully does not prove lossless formatting.

The outlined checks use existing subtitle files, not a new Whisper run. For supported public media without an adequate track, [TubeText's public examples](../README.md) document extraction or transcription options. This example uses synthetic data; no Subtitle Edit job or Actor was run.
