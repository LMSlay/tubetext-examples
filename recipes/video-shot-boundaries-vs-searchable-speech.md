# Keep speech searchable when it crosses a shot boundary

A search for “replace the filter” should find the spoken phrase even if the picture cuts between “the” and “filter.” Store the phrase once with its own time range. Keep picture cuts and thumbnails separately so an editor can use both without losing part of the sentence.

## A four-second example

These times are fictional and refer to one revision of the same clip.

| Evidence | Source time | What to store |
| --- | --- | --- |
| Shot A: presenter | 00:00–00:02 | Shot A and its thumbnail time |
| Shot B: filter close-up | 00:02–00:04 | Shot B and its thumbnail time |
| “Replace the filter” | 00:01.65–00:02.28 | One spoken phrase, linked to both shots |

Return one hit for the phrase. Play from just before 00:01.65 so the editor hears its beginning. A thumbnail may come from Shot B because it shows the filter; its timestamp is still a picture reference, not where playback should begin. Use the positive overlap of the two ranges to associate the phrase with each shot. A phrase ending exactly on a cut belongs only to the earlier shot under this rule.

## Check what each signal can tell you

- Keep the source ID and revision on both sets of results. If an intro was trimmed, rebuild or remap the time ranges before attaching the old captions to the recut.
- On footage verified to have no speech, keep the visual results without transcript hits. If transcription wasn't run or failed, mark speech coverage as unknown. A [FFmpeg scene-change marker](https://ffmpeg.org/ffmpeg-filters.html#scdet) is based on picture changes, so it can't settle either case.
- In the [Video Breakdown AI output schema](https://apify.com/tubetext/video-breakdown-ai/output-schema), optional `shots` and `pacing` can help locate visual changes, while `transcript` is described as the spoken script. Use separately verified timed captions, or check against the source audio, before citing a precise phrase range. The schema doesn't promise word-level timestamps or timeline editing.

This is a static indexing example, not a live Actor run, an editor integration, or a transcription accuracy test.
