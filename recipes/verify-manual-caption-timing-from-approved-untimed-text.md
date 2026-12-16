# Verify manual subtitle timing from approved untimed text

Use this checklist when you already have approved wording and need to time it against a video by hand. Imported lines are a draft until a reviewer assigns them real cue intervals. Automatically spaced or all-zero placeholders are not delivery timestamps.

1. Keep an untouched copy of the approved text. Import a separate copy and compare line count, order, and text before timing. If the editor requires placeholder times, keep that draft separate from publishable subtitle files.
2. Review the exact cut that will be delivered. Set each cue's start and end from the relevant visible action and the agreed captioning workflow. For sign-language footage, work from the approved wording and consult a qualified reviewer where needed; audio-only transcription cannot validate the timing or meaning of signing.
3. Before export, look for unset cues, zero-duration intervals such as 00:00 to 00:00, and end times beyond the video. A cue may start at 00:00 if it has an intentional positive duration. Check alignment in playback even if all intervals pass format checks: a valid-looking auto-generated timestamp can still be wrong.
4. Reopen the exported SRT or VTT in the delivery player. Check the first and last edited cues and several pauses or transitions. Verify that wording and order still match the approved text, except for intentionally reviewed edits.

[Subtitle Edit #17716](https://github.com/SubtitleEdit/subtitleedit/issues/17716) includes a request to start from untimed text. Ten synthetic checks covered missing or invalid intervals, a valid zero start, and changes to approved line count, order or wording. No editor, sign-language interpretation, or real video alignment was tested.
