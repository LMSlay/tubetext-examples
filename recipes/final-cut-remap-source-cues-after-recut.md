# Remap source subtitles when a clip is repeated or trimmed in Final Cut Pro

Changing **Relative to Timeline** to **Absolute** can fix a uniform [SRT import offset](final-cut-pro-srt-relative-vs-absolute.md). It cannot fix a recut where the same line appears twice or is removed by a trim. Use the source range and each placement in the current edit.

## A point marker can land twice

In [Apple's FCPXML example](https://developer.apple.com/documentation/professional-video-applications/describing-final-cut-pro-items-in-fcpxml?language=objc), the retained clip starts at source 15 seconds, lasts five seconds, and starts at project 5 seconds. A chapter marker at source 18 seconds lands three seconds into that clip, at project **8 seconds**. In a fictional repeat starting at project 25 seconds, it would also land at **28 seconds**. A source marker at 21 seconds is outside both copies.

For a simple, unretimed clip, with the same asset and time origin: `project time = placement + (source time - source in)`. Use the placement and source range of each clip separately. For nested or retimed clips, resolve their own time mappings before reusing this formula.

## A subtitle is a range, not a point

Intersect the subtitle's source interval with the retained source range before mapping both ends. At a cut, inspect the remaining speech: a clipped interval may need shorter text or no caption at all. Do not shift the whole cue or copy an entire sentence into frames that no longer contain it.

Synthetic frame example, using [rational frame times](https://developer.apple.com/documentation/professional-video-applications/timing-attributes) of 1001/30000 seconds per frame:

| Source cue | Clip source range | Project start | Mapped occurrence |
| --- | --- | ---: | --- |
| Point at frame 540 | [450, 600) | 150 | Frame 240 (8.008 s) |
| Same point | [450, 600) | 750 | Frame 840 (28.028 s) |
| Cue [590, 615) | [450, 600) | 150 and 750 | [290, 300) and [890, 900), then check the audio |
| Cue [630, 640) | [450, 600) | Either | No occurrence |

Use the exact asset and project revision, and play through each retained occurrence before exporting. [TubeText Shot-by-Shot](https://apify.com/tubetext/shot-by-shot-video-analysis) supplies source-facing timecodes for reference; it does not prove editable FCPXML, a frame-accurate range, or correct subtitle placement in your recut. No Actor, Final Cut import, or video rendering was used here.
