# Verify a spoken number before copying it from a transcript

A transcript can contain the right digits but the wrong number for your table. Before extracting a quantity from a public podcast or video you are allowed to process, keep the source words, unit, qualifier and time range. A cue in [WebVTT](https://www.w3.org/TR/webvtt1/) gives you a playback interval to inspect; it is not proof the transcription is correct.

In this fictional example, someone says: “We budgeted **fifteen** hours. It actually took **fifty** hours, including setup.”

| Cue interval | Exact wording in this fixture | Safe structured value |
| --- | --- | --- |
| 00:10–00:13 | “We budgeted fifteen hours.” | planned: 15 h |
| 00:13–00:17 | “It actually took fifty hours, including setup.” | actual: 50 h; includes setup |

- Keep both rows, even if your report only needs the actual. A number found without its qualifier might become an incorrect actual of 15 h.
- If the next sentence is “That was across two people,” keep it alongside the original cue before deciding what the hours measure. Don't infer per-person time from an aggregate.
- If the caption says “fifteen” but the recording is ambiguous, keep the original caption text, mark the normalized value unresolved and point to the exact cue. Check the audio or a reliable source before editing the export. If you calculate a value, mark it derived rather than quoted.

When a publisher already has a timed transcript aligned to the same cut, start there. For genuinely missing transcripts on supported authorized public media, the [TubeText Podcast Transcript Actor](https://apify.com/tubetext/podcast-transcript) is one way to obtain a draft. Preserve a source link, version and cue alongside any corrected numbers. This fixture is fictional and tests the distinction between planned, actual and unresolved values, not transcription accuracy. No media or Actor was run.
