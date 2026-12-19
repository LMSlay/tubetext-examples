# Audit a batch of caption imports without replacing reviewed tracks

A folder of generated SRT files is not evidence that every destination video plays the right captions. Track the import independently from generation and check what actually appears on playback.

Use one manifest row per destination video ID, cut/version, language and track role. English subtitles and English captions for deaf and hard-of-hearing viewers can be different tracks. Preserve the source file and the currently reviewed caption; a filename alone is not a reliable match.

| Synthetic row | Evidence | Next step |
| --- | --- | --- |
| V101, cut 3, en-US captions | Export exists and reviewed destination track is already visible | Preserve; do not upload over it |
| V102, cut 2, es subtitles | Export validated, upload timed out, destination not checked | Check target before retrying; timeout may be ambiguous |
| V103, cut 1, en subtitles | Upload received for correct video, but readback shows no target track | Check processing status; don't report complete |
| V104, cut 4, en captions | Export is cut 3 | Hold for version mismatch, even if durations match |
| V105, cut 1, en captions | Target track visible and sample matches exact cut and language | Mark verified; no regeneration needed |

Run the check on one known video before processing the whole batch. On each completed row, spot-check first and last cues and a point where speaker labels or sound cues matter. Keep format-only edits separate from words, labels or timestamps changed. A passed sample confirms that sample, not every cue. If a source is already good, resolve the failed import rather than ordering another transcription.

This is a static checklist, not a live Wistia or TubeText integration. [Wistia's documentation](https://support.wistia.com/en/articles/8274062-transcripts-and-captions) distinguishes uploading existing captions from ordering captions.
