# Verify that a manually selected subtitle overrides an automatic match

A player may automatically load a sidecar that shares the video filename. If the viewer explicitly chooses a different file, check that the captions on screen come from that selection, not from the earlier automatic match.

## Prepare two distinguishable files

Use a clip you own called `interview.mp4`. Put a cue reading **AUTO marker** in `interview.srt` and a cue reading **MANUAL marker** in `reviewed-en.srt`, both from 00:00:02,000 to 00:00:04,000. Keep format, timing and language the same so only the source selection differs. Use synthetic text, not a private transcript.

| Action | What to verify at 3 seconds |
| --- | --- |
| Open the video and let the supported automatic match load. | The visible cue is **AUTO marker**. If no auto-match is supported, record that separately. |
| Choose `reviewed-en.srt` explicitly. | The mismatched filename is accepted where manual selection is supported. Only **MANUAL marker** appears. Seek away and back to check the new selection persists. |
| Clear the manual selection, then choose it again. | Check the player's documented clear behavior first, which may restore auto-match or turn subtitles off. Choosing the file again must return **MANUAL marker**. |
| Attempt a missing or unreadable subtitle from a user-selected source the player supports. | Record the visible error or documented fallback. A still-visible old cue must not be presented as proof that the new file loaded. |

Check outside the cue at 5 seconds, too. Record three things separately: the file just chosen, the selection the player reports and the cue actually drawn. If only the menu changes, keep the test as a failure. Do not infer network-source or remote API support from local file selection.

A [public request for manual subtitle selection](https://github.com/finchett/Mizune/issues/144) motivates this synthetic checklist. It is not a result from that player. TubeText exports can provide inputs for supported sources; filename matching and playback are responsibilities of the destination player.
