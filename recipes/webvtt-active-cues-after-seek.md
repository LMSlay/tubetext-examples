# Check which WebVTT caption should show after a seek

If captions play normally from the beginning but stick or disappear after scrubbing, test the player at the destination before changing the timestamps. After seeking, the relevant clock is the current position in the video, not the time since playback started or the last caption the player displayed.

## Try a forward jump and a backward jump

In this fictional example the caption file and video describe the same edit. Caption A starts at 00:02 and ends at 00:04. Caption B starts at 00:07 and ends at 00:09.

| Seek action | Expected with the track showing |
| --- | --- |
| Jump from 00:00 directly to 00:08 | B appears even though you skipped its start. |
| Jump back from 00:08 to 00:05 | No caption; B should clear. |
| Land at exactly 00:04, then at exactly 00:07 | A has ended at 00:04; B begins at 00:07. |

Pause at each destination after the seek completes so playback does not move past the test point. Run the same check in a known-good player with the same file. If both players show the wrong words at the same time, check the video edit and the cue boundaries. If only one fails after seeking, record the starting point, destination, and selected track before changing the file.

The [HTML media standard](https://html.spec.whatwg.org/multipage/media.html#time-marches-on) determines active cues from playback position: the start counts, the end does not, and multiple cues may be active. A hidden track can have active cues without displaying them. [WebVTT timings](https://www.w3.org/TR/webvtt1/) are offsets relative to the synchronized media. The fixture above is an expected result, not a test of a specific player.
