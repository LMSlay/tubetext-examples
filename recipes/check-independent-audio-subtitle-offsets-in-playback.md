# Check audio and subtitle offsets independently

A shared timeline is useful only if adjusting one track leaves the other track and your current frame where they were. Use a small marker fixture to check the player and the exported subtitle file separately.

## Synthetic fixture

Make a test video with a flash at **5.000 s**, a short beep at **5.000 s**, and a subtitle that starts at **5.000 s**, labeled MARKER. Reset both offsets. In this worksheet, a positive delay means the event happens **later**; check your player's convention before typing a number. Use the same timeline origin and set a tolerance appropriate to the actual frame rate and audio measurement.

| Case | Beep on media timeline | Subtitle onset | Flash |
| --- | --- | --- | --- |
| Baseline | 5.000 s | 5.000 s | 5.000 s |
| Audio delayed by 250 ms, subtitles unchanged | 5.250 s | 5.000 s | 5.000 s |
| Audio reset, subtitles delayed by 250 ms | 5.000 s | 5.250 s | 5.000 s |
| Both reset | 5.000 s | 5.000 s | 5.000 s |

## Test the adjustment and the handoff

1. Pause on a recognizable frame before the marker. Note the displayed time and frame. Adjust only audio, then switch panels and confirm neither the frame nor the subtitle setting moved. Replay around the marker and check that the beep actually moved, not just its waveform drawing.
2. Reset audio and move only subtitles. Repeat the paused playhead check, then verify the subtitle really renders later while the original beep and flash remain aligned. Reset audio and subtitles independently when both are nonzero to catch a shared reset.
3. Close and reopen the media. Record which delays the player promises to save and verify those values, or verify the defaults if changes are session-only. Check audio-only and subtitle-only media as separate controls if those modes are supported.
4. Compare the original SRT cue times with the exact file you plan to hand off. A viewing delay should not be treated as an exported change. If you intentionally export retimed captions, verify the new cue start and end in the file and play it in a fresh player session with offsets reset. Otherwise the same delay could be applied twice.

Fix a confirmed track offset before asking for a new transcription. If the gap grows as playback continues, test a marker near the end as well; a simple fixed delay cannot fix drift from unequal time scales.

[406labs/player #113](https://github.com/406labs/player/issues/113) requests drag and reset controls that change one track without moving the other or the playhead. It was open when checked. This is a static checklist, not a player, export or TubeText runtime test. TubeText can supply source captions for supported inputs; it does not control offsets in the destination player.
