# Map TTML wall-clock cues to recording-relative SRT

A time value like 23:59:58 can be valid in a subtitle document without meaning a cue almost 24 hours into the video. Before exporting to SRT, identify the clock that governed the source and the start of the recording you intend to play.

## Read the original time base

W3C TTML2 distinguishes the document's media, SMPTE and real-clock coordinate spaces. The default when the parameter is absent is media time. A document with `ttp:timeBase="clock"` uses real-time coordinates; its `ttp:clockMode` may be UTC (the default), local or GPS. A wallclock expression is valid only with the clock time base, and frame notation is not valid with that base. Do not treat local time as UTC without recording the actual zone, or GPS as UTC without a verified conversion.

The clock-time coordinate is independent of media playback: pausing or changing playback speed does not pause the source's real-time clock. First resolve the source dates, epoch and any relevant timing containment in the TTML. Then separately establish how resolved absolute instants map to the actual recording. Container creation metadata, webpage publish date and the time a caption was received by a viewer are not reliable substitutes for that mapping.

## Invented example: a recording across UTC midnight

Assume the author used `ttp:timeBase="clock" ttp:clockMode="utc"`. The following are resolved dated cue instants (not a complete TTML parser or file). An independently verified recording time map gives video position 00:00:00.000 at **2026-12-30 23:59:55.000 UTC**, continuous at one media second per real second, with no gap, edit or clock discontinuity.

| Source cue begin | Source cue end | Recording-relative interval |
| --- | --- | --- |
| `wallclock(2026-12-30T23:59:58.000)` | `wallclock(2026-12-31T00:00:01.500)` | 3.000–6.500 s |
| `wallclock(2026-12-31T00:00:03.250)` | `wallclock(2026-12-31T00:00:05.000)` | 8.250–10.000 s |

Subtract the verified recording origin from each resolved instant, not from its time-of-day field. For this simple continuous timeline, export:

```srt
1
00:00:03,000 --> 00:00:06,500
The recording continues.

2
00:00:08,250 --> 00:00:10,000
The next caption.
```

A naive subtracting midnight's seconds of day from the previous day's origin yields a large negative value, not a missing cue. Shifting all cues by one day would also break the first cue. Confirm both start and end on the intended recording, including cues on both sides of the date boundary.

## When the recording origin is not enough

- If a cue lacks its date and the processing epoch is unavailable, a plausible time of day is not proof of which date applies.
- If the capture was paused, clipped or restarted, resolve the real-clock-to-recording mapping for each continuous segment. A single origin subtraction may predict incorrect cue times or assign dialogue to a cut section. Do not silently clamp unresolved negative starts or manufacture missing time.
- A local daylight-saving transition, leap-second boundary or GPS clock requires appropriate clock conversion first. The example avoids these conditions; ordinary date subtraction does not implement TTML's full timing semantics.
- Preserve the original time base and source file. SRT is a derived playback artifact; it does not carry that document-level clock or all formatting. Validate the actual playback copy before calling it synchronized.

[TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast/output-schema) documents optional SRT and timestamped text for supported video transcripts and a captions/AI source indicator. Those can be useful on a known video timeline, but the public schema does not promise absolute capture timestamps, TTML import, GPS/UTC mapping, or alignment to a separate recording. If an existing timed caption is good, diagnose its clock first rather than assuming fresh recognition is required. This is a static synthetic example; no Actor ran.

Sources: [W3C TTML2](https://www.w3.org/TR/ttml2/), §§7.2.2, 7.2.11, 12.3 and normative Appendix I, checked 2026-12-30.
