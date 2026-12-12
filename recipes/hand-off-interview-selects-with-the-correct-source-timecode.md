# Hand off interview selects with the correct source timecode

A transcript timestamp usually tells you how far to seek into the file that was transcribed. An editor may need the camera clip's source timecode instead. A clip that starts at `01:00:00:00` doesn't reset that clock just because a proxy or transcript starts at zero. [Premiere's timecode documentation](https://helpx.adobe.com/premiere/desktop/organize-media/apply-labeling/choose-timecode-display-format.html) distinguishes the source clip's timecode base from the sequence timebase.

## One row per verified select

Record the exact media ID and revision, the transcript's language, the quoted text, and the checked playback start and end in seconds. Add an absolute source timecode range only if the editor confirms the mapping and frame convention. Mark sequence timecode, proxy offsets and source timecode as different fields. Keep the origin and rate with any frame-based range.

| Situation | What to hand over |
| --- | --- |
| Exact camera clip, known frame rate and origin, alignment verified | Playback range and the verified source timecode range |
| Proxy or trimmed export | Playback range and its file revision. Add camera timecode only after matching the edit or proxy to the camera source |
| Variable frame rate, retime, unknown source origin or ambiguous boundary | Playback range and a review note; no guessed frame numbers |
| Premiere already has a verified native transcript | Reuse its [text-based editing and paper edit tools](https://helpx.adobe.com/uk/premiere/desktop/edit-projects/edit-video-using-text-based-editing/create-a-sequence-with-paper-edit.html) rather than rerunning transcription |

**Fictional example:** An unchanged source clip starts at `01:00:00:00` and uses exactly 25 fps, non-drop. Its verified playback range `12.320–14.800 s` maps to source `01:00:12:08–01:00:14:20`, as those offsets land on frame boundaries. That arithmetic stops applying if the proxy starts later, the clip was retimed or the start timecode is wrong.

Before delivery, open the original and confirm that both ends still match the quote. For confidential interviews, verify both the intended audience and the contents you share. Redacting a transcript doesn't remove the same words from the audio, and exported filenames can also contain quotes. [Bristlenose documents that distinction in its clip exports.](https://bristlenose.app/docs/export-clips.html)

[TubeText Any Video Podcast Transcript](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) can provide draft timed captions for supported material you have permission to process. Enable `includeSrt` if needed. It doesn't verify camera timecode, produce an editing timeline or import text into Premiere's native transcript panel. This is a static handoff example, not a live edit or transcript run.
