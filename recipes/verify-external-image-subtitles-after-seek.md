# Verify external image subtitles after seek and resume

A subtitle visible during playback from the beginning can still disappear after someone skips ahead. Check the same source moment on the same delivery path before changing timestamps or recreating the subtitles.

[Jellyfin issue #18938](https://github.com/jellyfin/jellyfin/issues/18938) reports that an external graphical `.sup` track was burned in during uninterrupted playback but omitted expected cues just after midstream starts. Later cues appeared in sync. The report points to different start times for separate inputs. [FFmpeg's documentation](https://ffmpeg.org/ffmpeg.html#Main-options) explains that input seeking can be relative to each input's start time. This is not proof that every missing subtitle is a clock problem or that every Jellyfin client or track type is affected.

## Compare at the same time in the source video

1. Keep the approved video and sidecar intact. Note the exact subtitle track and whether the server burns it into the video, the player displays it separately, or another path is in use. [Jellyfin's playback guide](https://jellyfin.org/docs/general/post-install/transcoding/#types-of-transcoding) distinguishes these delivery paths.
2. Play straight through a known visible cue. Record its time relative to the source video, not elapsed time since opening the player. Also record a known gap and a later visible cue. Repeat with a second target so you don't rely on one transition.
3. Seek just before each selected cue, and separately resume near it. On the same player and delivery path, compare what appears at the recorded source times. For burn-in, look at the actual delivered video; an enabled subtitle label doesn't show that those pixels reached the output.
4. Describe the result narrowly. Name which cues disappear, which recover, and which modes reproduce it. If the path or track changes, treat that as a separate control and leave dissimilar runs out of the comparison.

| What you find | What it supports |
| --- | --- |
| Known cue visible in straight playback but absent at the same source time after a restart | A restart-dependent delivery problem on the tested path. |
| Reference has no cue at that time | An expected gap, not proof of missing rendering. |
| Cues appear on restart but stay shifted later | Investigate timing separately; this isn't simply a start-of-playback omission. |
| Different file, track, or delivery path | Not a matched comparison. |

Test an alternative supported route only on an approved copy and verify cue coverage there before relying on it. Don't apply a blanket time shift to fix skipped cues, or replace a graphical track with OCR or a new transcript as though it preserved the approved subtitles. TubeText transcription and subtitle exports do not diagnose a delivery player's seek behavior.
