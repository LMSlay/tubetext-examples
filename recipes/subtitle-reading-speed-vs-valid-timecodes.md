# A valid subtitle cue can still be too fast to read

**Check file syntax and reading time separately.** A subtitle can appear at the right moment and pass a parser, but disappear before a viewer finishes reading it. The [WebVTT format specification](https://www.w3.org/TR/webvtt1/) defines cue timing and structure. A delivery style guide, such as [Netflix's English (UK) Timed Text guide](https://partnerhelp.netflixstudios.com/hc/en-us/articles/30806198616339-English-UK-Timed-Text-Style-Guide), sets different constraints. Its adult-program example is up to 20 characters per second; that is not a universal platform or language rule.

## Test the check with a cue that should fail

For a synthetic test, use the same 52-character English sentence in two files: “Check the back of the label before you open the box.” For this example, count spaces and punctuation and exclude the surrounding quotation marks.

| Cue start → end | Duration | Characters per second | Result under a fictional 20 CPS gate |
| --- | ---: | ---: | --- |
| 4.000 s → 5.500 s | 1.5 s | 34.7 | Flag it even though times increase. |
| 4.000 s → 7.000 s | 3.0 s | 17.3 | Passes the speed check only. |

Keep both fixtures. If both pass or both fail, check the text count, whether timestamps are in seconds or milliseconds, and whether style tags entered the count. Don't drop every fast cue from a usable transcript; surface it for review.

## Check the edited video before delivery

Use the project's counting and reading-speed rules for its language and audience. If a cue is dense, consider shortening it without losing meaning or adjusting its timing where the speech, next cue and edit permit. Splitting the same words within the same total time does not create more reading time. Watch the final export once: readability can still fail because of line breaks, overlap, background contrast or a new cut.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents optional SRT output for supported sources. Treat it as input to your review, not as pass evidence for a subtitle style guide. No video or Actor was run for this example.
