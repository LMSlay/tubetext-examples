# Compare transcript APIs without treating more segments as better coverage

Two APIs can split the same sentence differently. The number of returned segments is useful for checking a response shape, not for choosing the more complete transcript. The [WebVTT specification](https://www.w3.org/TR/webvtt1/) defines cues as timed pieces of text and allows overlap in subtitle tracks. Do not add cue durations as if they were independent.

Here is a fictional 12-second source with speech throughout:

| Result | Cue intervals in seconds | Cue count | Time covered by at least one cue |
| --- | --- | ---: | ---: |
| A | 0–4, 4–8, 8–12 | 3 | 12 s |
| B | 0–2, 2–4, 4–6, 6–8, 8–10, 10–12 | 6 | 12 s |
| C | 0–2, 1–3, 2–4, 3–5, 4–6, 5–8 | 6 | 8 s |

A and B cover the same clock interval; neither wins by count. C has as many cues as B and its raw durations sum to 13 seconds, yet it leaves the final four seconds uncovered. Merge overlapping or touching intervals **for measurement only**. Do not rewrite the original cues or remove repeated spoken text on that basis.

For a provider trial, use one video ID, edit and language at a time. Separate existing captions from audio-generated transcription. Compare both providers to the same manually checked start, middle and end phrases, and account for meaningful silence before you label a gap as lost speech. Record no caption, incomplete transcript and vendor error separately. Count usable videos, not caption segments, in your cost-per-delivery denominator. Keep failed-call charges in the numerator, using each provider's actual billed unit.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/output-schema) documents transcript, language and optional raw segments. For a caption-only comparison, see the [input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema) for the separate AI fallback setting. I maintain TubeText; this is a synthetic acceptance test, not an Actor run or a comparative performance claim. For a transcript with matching endpoints but a missing interior, see [the gap check](transcript-interior-coverage-gap.md).
