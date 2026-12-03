# Check SRT cue ends against the actual media duration

I maintain TubeText. This is a static validation checklist, not an Actor run.

A transcript can have valid SRT syntax and still end after the video. In [a report from a separate local transcription project](https://github.com/ngpestelos/transcribe/issues/16), a cue ended about 29 seconds past the source even though the job reported success. This is not evidence of the same behavior in TubeText.

1. Measure the exact file you will hand off, not another edit or the duration rounded in a player. For a local file with a zero-based playback timeline, [ffprobe](https://ffmpeg.org/ffprobe.html) can report the container duration: `ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1 input.mp4`. If it is absent, or if an edit list, trim or offset makes that duration incomparable, record **not checked** until you have a matching playback timeline.
2. Check **every** cue: start must be nonnegative; end must be greater than start; end must not exceed the independently measured duration. Treat any agreed container-rounding tolerance as a separate policy, not a silent correction. For JSON segments, compute end as start plus duration, then check that separately from the SRT. A timestamped text line often gives only the start.
3. Hold the handoff if a cue exceeds the bound. Save the original output, cue number, difference and media identity. Check whether the editor used a cut or offset copy before reprocessing or paying for another run. Passing the bound check does not prove that the words are accurate or in sync.

| Synthetic source duration | Synthetic cue end | Strict bound check |
| --- | --- | --- |
| 90.125 s | 00:01:29,900 | Passes the end bound |
| 90.125 s | 00:01:36,000 | Hold: 5.875 seconds beyond the end |
| unknown | 00:01:29,900 | Not checked |

[YouTube Transcript Fast’s input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents optional `includeSrt` and `includeSegments`. Use the copies you already exported if you have them. The input schema does not establish that the delivered cues were independently validated against the exact file in your editor. If the whole file is offset rather than just out of bounds, see [the relative versus absolute timeline check](final-cut-pro-srt-relative-vs-absolute.md).
