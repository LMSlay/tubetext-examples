# Check MKV subtitle timing before rerunning transcription

An extractor can finish successfully and still write the wrong cue times. In a [reported CCExtractor case](https://github.com/CCExtractor/ccextractor/issues/2581), the same subtitle source was muxed into two files. The extracted SRT from the file with a non-default Matroska time scale had doubled starts and durations in the reported sample. An independent packet probe matched the original. That is a reason to inspect the export, not a universal correction.

1. **Confirm the track.** Compare the exact video revision, subtitle stream index, language and track flags. Separate any deliberate edit, trim or timestamp shift.
2. **Get three views.** Use the approved source SRT, packet start/duration from an independent reader on the exact track, and the newly extracted SRT. Keep the original untouched. Compare in seconds, not raw container ticks. [Matroska's timing notes](https://www.matroska.org/technical/notes.html) describe how timing is represented.
3. **Check spacing and duration at several points.** Compare early, middle and late cues by text and order. A fixed shift changes starts but not spacing or durations. A scale error changes the spacing and often durations, so the amount of drift can grow. Missing/reordered cues, edits and wrong tracks need separate investigation.
4. **Verify the delivered file.** If the independent packet read matches the known source but the new SRT does not, keep the approved source for the unchanged edit or use a verified extraction path. Watch early and late cues on the intended player. If the source and independent reader disagree, resolve the timeline first. Don't apply a global divide-by-two to unverified files.

| Synthetic reference starts (s) | Extracted starts (s) | What to check |
| --- | --- | --- |
| 1, 3, 7 | 2, 4, 8 | Fixed offset if durations are unchanged |
| 1, 3, 7 | 2, 6, 14 | Scale-like pattern; verify durations and source independently |
| 1, 3, 7 | 1, 3, 7 | Starts match; check end times and playback too |
| 1, 3, 7 | 1, 7 | Missing cue or wrong track, not a shift formula |

If your original SRT came from [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/output-schema), keep it as a reference for the exact audio it was generated from. TubeText does not repair Matroska container timing. These examples are invented; no extractor or transcription service was run for this guide.
