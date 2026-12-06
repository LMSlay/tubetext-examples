# Offer a plain transcript when subtitle timings are unavailable

A transcription job can return readable text without enough timing data for an SRT or VTT file. A working “download subtitles” button should not invent evenly spaced cues just because the plain text is nonempty.

## Check the export before enabling it

1. Keep the text response separate from timed segments. If only text is present, offer TXT and explain that timed subtitles are unavailable. An explicitly empty/no-speech result is different from missing times.
2. Verify a common media clock and unit. For segments with start and duration, compute the end from both; reject non-finite, negative-start, zero-length, or backwards timing. After rounding to the intended export precision, make sure the interval is still positive. For a clip editor, check that the cues refer to the same asset revision and timeline.
3. Apply the target format’s rules. WebVTT uses nondecreasing cue starts and requires each cue end to follow its start; caption cues may overlap. Don't “fix” an overlap by deleting speech. If any rows are rejected, disclose that the resulting export is partial or decline to generate it. Don't silently relabel a partial file as complete.

## Static checks

| Returned data (invented) | Safe output |
|---|---|
| Plain text only | TXT; subtitle timing unavailable |
| Two cues, 1.20–2.15s and 2.10–3.00s | Valid cue intervals; overlap alone is not an error |
| One cue starts at 4.10s and ends at 3.90s | Flag timing error; no unqualified subtitle export |
| Positive interval rounds to equal start/end at millisecond precision | Flag or review; no invented duration |

[Tubetext Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) has optional `includeSrt` and timed segments in seconds. Check the response rather than assuming a requested field is usable, or that VTT is automatically supplied. The [WebVTT specification](https://www.w3.org/TR/webvtt1/) covers timing and cue syntax. Valid timestamps do not prove word alignment or full speech coverage. The examples are static; no audio, Actor or editor ran.
