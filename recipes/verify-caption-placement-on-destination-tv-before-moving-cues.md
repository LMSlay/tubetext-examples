# Verify caption placement on the destination TV before moving cues

If captions sit too high on a TV, first check what controls their position. Moving every cue to the bottom can trade one problem for another: it may cover a name banner, obscure text, or put captions outside the visible picture.

1. **Compare the same edit and track.** Record the asset version, selected language and caption role, plus the destination player, display mode, aspect ratio and zoom. Compare with a known reference at the same cue times.
2. **Separate the layers.** In an approved preview, check whether the text remains when the player’s caption track is switched off. Persistent text may be part of the video; verify that before editing a sidecar. For selectable captions, compare the authored cue positioning with the player and TV settings. [WebVTT cue settings](https://www.w3.org/TR/webvtt1/#webvtt-cue-settings) can specify position; that does not prove the destination will display it as expected.
3. **Check two different kinds of cue.** Sample normal dialogue and a cue placed deliberately to avoid something in the picture, such as a lower-third name caption. Compare fullscreen and the intended viewing mode. Check for clipping and overlap, not merely distance from the bottom.
4. **Change one layer at a time on a copy or approved preview.** If a viewer setting explains the difference, don't rewrite timing or positions in the original file. If an authored adjustment is needed, retain the original and the cue times, then verify both cue types and reopen playback to confirm the result.

| What you see | Next check |
| --- | --- |
| The text is baked into the picture | A selectable subtitle position setting will not move it. |
| The same track moves only when the display mode changes | Check player, aspect ratio and zoom before editing captions. |
| One cue sits higher while dialogue remains in the expected location | Check whether it is intentionally avoiding part of the picture. |
| The lower cue covers a name banner or is clipped | Do not approve the move; compare both cue types again. |

**Example:** On a fictional demo, dialogue at 00:20 looks too high in fullscreen. At 00:31 a separately positioned cue is above a speaker’s name. Test the fullscreen display first. A blanket downward shift could make 00:20 look better while making 00:31 unreadable.

[VesperTV issue #52](https://github.com/NoXqc/VesperTV/issues/52) reports a viewer’s preference for lower captions on a large TV. It does not establish the cause of the position or a universal preferred placement. This checklist was exercised against 12 synthetic decisions; no television, media or player was tested.
