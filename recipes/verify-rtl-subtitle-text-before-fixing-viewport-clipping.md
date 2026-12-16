# Check right-to-left subtitles before editing apparently missing text

If an Arabic or Hebrew line looks cut off in a narrow editor window, check the saved cue first. A clipped preview can look like a bad transcript even when the file still contains every character.

1. Make a copy of an approved UTF-8 SRT or VTT file. Pick a short cue and a long right-to-left cue containing a distinctive phrase, Latin letters, digits and punctuation. Keep the original text and cue times as your reference.
2. Read the saved cue in logical character order using a text editor or parser, not by copying what appears visible in the preview. Compare the full text and both cue boundaries with the reference. Keep punctuation and directional characters intact; don't reverse the string to make it appear right in one view.
3. Open the same saved file in the target player and in the editor. Compare wide and narrow windows, using the same font/settings for the width comparison. Check both ends of the line and the mixed-direction phrase. Record the app version, viewport and setting that show the problem.
4. If the stored cue matches and only the narrow view clips, preserve the file and adjust or report the display setting. If the saved cue differs, investigate import or save separately. If the delivery player clips too, fix and retest the delivery view before publishing.

[Subtitle Edit #17747](https://github.com/SubtitleEdit/subtitleedit/issues/17747) documented a right-to-left clipping report and was closed when checked. Nine synthetic assertions exercised unchanged cue data, changed text/timestamps, and simple visible/not-visible scenarios. They did not render right-to-left text, test bidirectional layout or verify a specific app version.
