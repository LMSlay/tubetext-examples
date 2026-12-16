# Verify podcast overlay captions after a seek or episode change

Use an approved podcast SRT or VTT file to check an existing desktop caption overlay after seeking, changing playback speed, or switching episodes. This checklist does not create or enable an overlay.

## Build a fixture that reveals stale text

Use one short, authorized audio file with two clearly different captions and a silent gap between them. Use a different first caption on a second episode. Record the expected caption at each cue boundary and in the gap. Confirm that the main player reads the correct subtitle track before checking the overlay.

| Action | What to check |
| --- | --- |
| Minimize the main window and play through the gap | The overlay clears when the caption ends. It does not hold the previous line through the gap. |
| Seek forward across the gap, then backward | The overlay follows the new media position in both directions, rather than waiting for the next scheduled cue. |
| Change playback speed | The right cue follows the media position. A wall-clock timer that still assumes normal speed will drift. |
| Pause and resume | While paused, the overlay follows the documented pause setting. After resume it reflects the current cue, not the next line from a stale timer. |
| Switch episodes with the main window hidden | The first episode's caption disappears. A late event from the first episode cannot replace the new caption. |

For a reproducible result, record the episode ID, current media position, expected cue, and visible cue for each action. Distinguish a wrong caption from a correct caption that appears late. If you measure delay, use the same capture for the player position and the overlay; don't infer latency from when a subtitle file was downloaded.

This checklist follows the overlay request in [radio-desktop #7](https://github.com/hmgle/radio-desktop/issues/7). Ten synthetic state checks covered cue boundaries, a gap, backward seek, pause/resume, episode switch and rejection of a late callback. They did not test real rendering, window behavior, playback-rate clocks or timing on any OS.
