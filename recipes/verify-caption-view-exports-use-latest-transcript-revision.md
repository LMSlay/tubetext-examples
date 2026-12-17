# Verify each caption-editor download contains the latest revision

The editor can show a corrected caption while one download button still returns the old file. Check the actual artifact from each view and format instead of trusting its filename or the preview.

## Make two changes you can distinguish

Use a small synthetic transcript with a cue at 00:00:04,000–00:00:05,500. Save it first with **Revision Amber**, export a baseline, then replace the text with **Revision Violet** and save again without moving the cue. Capture the current revision ID if available. Keep the old files in a separate folder so the browser cannot silently substitute a previous download with the same name.

| Download path | What to check in the new artifact |
| --- | --- |
| Transcript view → HTML | Visible cue text says Revision Violet, not Revision Amber. If the format includes timing, check the cue's stored bounds. |
| Caption view → HTML | Same semantic result as the transcript view. Different markup is fine; old visible text is not. |
| Caption view → SRT/VTT | Parsed cue includes Revision Violet and the same start/end times. The sibling HTML path does not pass just because SRT or VTT passed. |
| Repeat after reopening the saved revision | Reopen the exported file itself or inspect its parsed content. Record any path that returns the old marker. |

If a hash matches an earlier artifact exactly after a deliberate text change, investigate. A different hash alone does not prove the export is fresh: metadata or whitespace can change while the visible cue stays stale. Record view, action, format, revision and actual downloaded marker; if an HTML export shows visible text different from its stored timing or transcript data, record both.

A [public editor report](https://github.com/hyperaudio/hyperaudio-lite-editor/issues/918) motivates these synthetic cases. This is not a test or fix of that editor. TubeText timed exports can supply initial content for supported sources; downstream editing and export state need their own checks.
