# Check the recording manifest before transcribing a missing chunk

A capture manifest can describe a segment even when no audio file was written. Before concatenating or transcribing, check whether each entry resolves to readable audio with the expected time span. A missing file is neither silence nor a transcription error.

| Fictional capture entry | Audio on disk | What to preserve |
| --- | --- | --- |
| A, 0:00–0:20 | 20 seconds of readable audio | Source start 0:00 |
| B, 0:20–0:32 | No file | A 12-second **uncaptured** interval |
| C, 0:32–0:50 | 18 seconds of readable audio | Source start 0:32 |

If you omit B and concatenate the readable clips, C starts at 0:20 in the joined file, not 0:32. A line at 0:24 in that joined file belongs at 0:36 on the original clock. Alternatively, a marked 12-second placeholder keeps the picture timing aligned, but is still not evidence that the room was silent.

1. Keep the original manifest. In a derived copy, classify each entry as readable, missing, or unreadable; don't silently replace one with another or assume a nonempty file decodes all the way.
2. If you retain only readable chunks, record each chunk's original start and joined start. Map cue spans back chunk by chunk and review cues that cross a seam. [FFmpeg's concat documentation](https://ffmpeg.org/ffmpeg-formats.html#concat) explains why file durations affect the next file's timestamps.
3. Transcribe only the surviving audio you are authorized to process; label the missing interval in captions, minutes, and any excerpts. If the source actually contains the words, use the separate [transcript-gap repair checklist](repair-transcript-gap-with-source-time.md).

[TubeText Video to Text](https://apify.com/tubetext/any-video-podcast-transcript) documents supported audio/video links and timed output. It cannot recover missing recording bytes. TubeText Labs maintains the Actor. This is a fictional timeline with no upload, decode test, or Actor run.
