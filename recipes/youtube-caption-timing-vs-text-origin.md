# YouTube auto-sync sets the timing; it does not tell you who wrote the captions

When checking an existing video’s subtitle export, record two things separately: **where the words came from** and **who supplied the cue times**. A creator can provide a transcript and let YouTube align it to the audio. That does not make the text an automatic speech-recognition transcript.

## Worked example (fictional tracks, no API or Actor run)

| What happened | Evidence to keep |
| --- | --- |
| Editor uploads already-timed subtitles | Keep the source subtitle file and the matching video ID. |
| Editor supplies text in Studio, then YouTube auto-syncs | Keep the supplied text and the resulting timed file separately. In authorized caption metadata, `isAutoSynced` tells you about synchronization. |
| YouTube creates a track from the audio | YouTube’s caption resource identifies a speech-recognition-generated track with `trackKind: ASR`. Verify names, numbers and timing before using it. |

A `standard` track is a regular track, **not proof that a human wrote or checked every line**. An SRT extension tells you the file format, not the text origin.

## Before re-transcribing a video

1. In [YouTube Studio’s subtitle workflow](https://support.google.com/youtube/answer/2734796), check which track the channel actually supplied. If you have authorized API access, use the [caption resource](https://developers.google.com/youtube/data/reference/rest/v3/captions) to distinguish language, track kind, timing and draft status. Do not assume an export from another tool exposes these fields.
2. Compare the same video and audio language. Spot-check a proper name, a number and a cue near the end. If the words are good but timing is off, fix alignment instead of replacing the transcript.
3. Keep a clean copy of the original before exporting or correcting a subtitle track. When provenance is missing, mark it unknown rather than inferring it from capitalization or the language label.

For supported published videos that still need a batch export, [TubeText YouTube Transcript & Subtitles API](https://apify.com/tubetext/youtube-transcript-fast) documents text and optional SRT output. It does not replace Studio for owner-side track metadata or editing. Check the fallback setting and [pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) before running; if you only want to compare existing tracks, turn off AI fallback.
