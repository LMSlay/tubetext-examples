# Check that active subtitles return after seeking

A cue can display during ordinary playback yet disappear when a viewer seeks into its middle. Test both paths on the exact player, track type, and delivered video.

Make an owned test video with two distinguishable cues. For example, Cue A is active from 5.000 seconds to just before 15.000; Cue B is active from 16.000 to just before 18.000. If your encoding includes a keyframe at 8 seconds, verify its actual position first rather than relying on an encoder setting.

| Observed playhead after seek settles | Expected cue |
| --- | --- |
| 4.5 s | None |
| 10.0 s (after a keyframe within Cue A, if present) | Cue A |
| Exactly 15.0 s | None, if the player lands exactly there |
| 16.5 s | Cue B |

1. Record the cue in continuous playback at each test point. Then repeat with forward and backward seeks, beginning outside the target cue so the result can't be explained by a subtitle already on screen.
2. Compare the actual settled playhead and selected track. For a boundary seek that snaps elsewhere, report the landing time and separately test just before and after the boundary. Do not call it an exact-boundary pass or fail if it landed away from that boundary.
3. If supported, test the embedded and external copies separately, with only one selected at a time. If the same source cue is present in the file and displays in continuous playback but fails only after seeking, investigate the playback path before changing the subtitle or retranscribing.

This is a static fixture, motivated by [Tunnel #4](https://github.com/siddharthrath1999/Tunnel/issues/4). No player, seek, codec behavior, or product fix was independently verified.
