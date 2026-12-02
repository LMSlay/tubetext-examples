# Keep the original YouTube caption download before making an SRT

If you edit the video, download the source track from YouTube before asking the API to convert it. Use the original-language file for your archive and keep delivery copies separately. An SRT that opens correctly can still omit formatting or positioning important to an editor.

The [YouTube captions download reference](https://developers.google.com/youtube/data/reference/rest/v3/captions/download) says that the request takes a caption track ID and requires permission to edit the video. With both `tfmt` and `tlang` omitted, the response uses the track's original format and language. This says how YouTube returns the stored track; it does not promise a byte-for-byte copy of an upload you originally sent.

| Need | Request for an authorized track | Verify |
| --- | --- | --- |
| Archive stored Spanish track | Omit both parameters | Track ID, source language and detected file format |
| Make an SRT for the editor | Set `tfmt=srt`, omit `tlang` | Same spoken text and expected cue timings; check any styled cues |
| Make an English reference | Set `tlang=en` and request a supported format if needed | Mark it as a machine translation and keep it separate |

If the API returns `400 couldNotConvert`, check the track processing status and parameter values, then check whether the original-format download works. A conversion failure alone does not establish that the track is empty. For authorization errors, see the [caption API permission checklist](youtube-caption-api-permission-vs-missing.md).

For supported public videos you are authorized to process, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/input-schema) can add an `srt` field with `includeSrt`. Use it as a delivery export rather than a copy of the original uploaded caption file or a method for accessing private tracks. This is an illustrative workflow; no API request or Actor was run.
