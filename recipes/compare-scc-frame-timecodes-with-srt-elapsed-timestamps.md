# Compare SCC frame timecodes with SRT elapsed timestamps

When moving a transcript to a broadcast caption delivery workflow, a correctly timed SRT can still be misaligned if its elapsed timestamps are mistaken for absolute source timecodes. Diagnose the time reference first rather than buying another transcription.

## Identify the clock before conversion

[AWS Elemental MediaConvert's input timecode and caption alignment documentation](https://docs.aws.amazon.com/mediaconvert/latest/ug/about-input-timecode-source-and-captions-alignment.html) distinguishes three behaviors:

- SCC and STL sidecars refer to positions in the input timecode timeline.
- SRT is positioned by elapsed time relative to the start of the video, even when the input timeline has a nonzero timecode.
- Embedded captions remain attached to the video frames in this workflow.

Other applications can interpret or convert captions differently. Read their import and output requirements; a matching filename extension does not prove delivery compatibility.

## Synthetic example: the first video frame is labeled 01:00:00:00

Assume an idealized exact 30 fps, non-drop timeline for the arithmetic only. The approved caption should first appear 12 seconds into the delivered video and leave after 15 seconds.

| Source field | Example | Intended elapsed time |
|---|---|---:|
| Original SRT start and end | 00:00:12,000 → 00:00:15,000 | 12–15 s |
| Verified timeline labels for the same boundaries | 01:00:12:00 → 01:00:15:00 | 12–15 s |
| Wrong SCC timeline label using zero origin | 00:00:12:00 | Before the input starts |
| Wrong SRT with 1-hour timecode added | 01:00:12,000 | 3612 s, outside a short clip |

These are time-reference examples, not encoded SCC packets or an actual conversion. Check the actual source frame rate, timecode mode (including drop-frame), start timecode, media version, trims, and target decoder. Do not calculate positions by multiplying nominal 30 fps for 29.97 fps content. Verify decoded caption appearance, not just the first SCC packet time; styled/encoded captions may use preloading or control characters. See the [MediaConvert supported caption formats and containers](https://docs.aws.amazon.com/mediaconvert/latest/ug/sidecar-captions-support-tables-by-container-type.html) for conversion constraints and the [Adobe supported caption formats](https://helpx.adobe.com/premiere/desktop/add-text-images/insert-captions/supported-file-formats-for-captions.html) for editor support.

## Delivery QA

1. Keep the original media identifier, original SRT, expected timeline start and exact frame rate/timecode mode. Use a separately named output, not an overwrite.
2. Check first cue, one midpoint near a cut and the final cue against the actual media. Compare both time axes; do not silently clamp a negative cue to zero or throw away out-of-range cues.
3. Validate the required SCC format, character repertoire, language/service, line placement, timing and caption text against the broadcaster's delivery specification in the intended decoder. A valid SRT or matching elapsed time is not proof of broadcast compliance.
4. If the content is correct and only the clock is wrong, correct the authorized delivery conversion rather than transcribing again. If the words or sound descriptions are wrong, review those against the authorized source separately.

The [TubeText YouTube transcript API](https://apify.com/tubetext/youtube-transcript-fast) documents optional SRT and timestamped segments in its [input schema](https://apify.com/tubetext/youtube-transcript-fast/api/openapi). For a video you have rights to process, these provide a starting point for reviewing timed text. They do not provide source camera timecode, SCC encoding or validation for television caption delivery. Check actual language/content and use an appropriate caption conversion and QA workflow. No media was fetched or processed here; this is a synthetic timing example. Consult the [current pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) before a run.
