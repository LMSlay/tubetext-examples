# Check prepared-ahead subtitle exports before marking them complete

A subtitle can appear correctly at the current playback position while the exported file covers only part of a recording. Some tools prepare captions ahead of playback, while others recognize speech only as it plays. For example, the [Realtime Subtitles project documentation](https://github.com/Preygle/realtime-subtitles) describes a preparation indicator and exports of captions processed so far. This describes its documented design, not an independent runtime test.

## Make the requested scope explicit

For media you are authorized to process, record the media identifier and revision, exact time range, selected audio language, requested subtitle language and actual output language. Record the export mode and whether any media range was skipped, unprocessed or changed during seeking. Separate three clocks:

- Playback position: where the viewer is now.
- Prepared media range: intervals actually processed for this media revision, language and mode.
- Exported artifact: the exact cues saved at a particular time.

A ready-for-playback signal, a seek to the end, or a successful export dialog is not enough to say the entire recording has been transcribed.

## Worked example (invented)

The requested video is 20 minutes long. At 08:00 in the video, a viewer exports captions with preparation confirmed from 00:00 through 12:00. The file is playable but the final eight minutes are outside the confirmed coverage. After seeking to 16:00, suppose a second processing interval covers 16:00–20:00, leaving 12:00–16:00 unprocessed.

| Observation | Verified processed intervals | Result |
| --- | --- | --- |
| First export | 00:00–12:00 | 12 / 20 minutes processed (60%); partial |
| Seek, then second export | 00:00–12:00, 16:00–20:00 | 16 / 20 minutes (80%); gap remains |
| Gap processed and new export | 00:00–20:00 | 20 / 20 minutes processed; review still required |

Processing coverage is not the ratio of subtitle cue durations to video duration: genuine pauses, music or silence may have no dialogue cue. The union of verified processing intervals is a scope measure, not recognition accuracy. Do not fill a missing interval with invented text, count overlapping processing twice, or infer silence from missing cues alone.

If the processing tool provides no reliable interval log, use the available original media and spot-check start, middle, end and seek boundaries. Label unverified coverage unknown; do not calculate a percentage from the last cue. Check cue time ranges against the requested clip, including absolute versus clip-relative timestamps. [WebVTT format](https://www.w3.org/TR/webvtt1/) provides a cue timing representation, not evidence that every spoken sentence was captured.

Preserve partial exports as separate files identified by source revision, target language and coverage. Never overwrite a reviewed complete file with a later partial export. If a source-language track is available but requested translated captions fail, retain the source version; it is not the translated deliverable. Do not bypass access restrictions or rate limits to obtain missing content.

## What TubeText provides

The [TubeText YouTube Transcript API](https://apify.com/tubetext/youtube-transcript-fast/output-schema) documents returned text, actual language, source (captions or AI), timestamps and optional SRT. Preserve those distinctions when maintaining an authorized transcript archive. It is a batch transcript service, not a live playback overlay or a translation renderer. Its public schema does not expose verified processed-range intervals for player seeks or guarantee a fully reviewed accessibility deliverable. Check the original media, output status, language, timing and content before accepting and publishing a transcript.

[Current input options](https://apify.com/tubetext/youtube-transcript-fast/input-schema) and [pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) explain fallback and fees; additional AI transcription can incur per-minute charges. No service was run for this example. All intervals and coverage numbers above are fictional.
