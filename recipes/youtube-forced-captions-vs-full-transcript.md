# Diagnose an incomplete YouTube transcript: was the caption track forced?

A caption file can open and have correct timestamps while covering only a few lines. In an **authorized** YouTube Data API caption listing, look at `snippet.trackKind` as well as `snippet.language`. YouTube describes a `forced` track as one that can play when no other caption track is selected, for example, to subtitle dialogue in a different language. Selecting the first track for `en` can therefore return the wrong kind of text.

## Inspect the role before using the file

This is a synthetic example from a fictitious five-minute video, not a live API result:

| Track | Language | `trackKind` | What inspection shows |
| --- | --- | --- | --- |
| A | `en` | `forced` | Two cues near 02:14 translate the only lines spoken in another language. |
| B | `en` | `standard` | Early, middle, and late dialogue all have captions. |
| C | `es` | `ASR` | A speech-generated track in a different language. |

For a full English transcript, inspect B first. If A is the only English track, label the result **partial: forced-only**, not **full transcript**. An empty listing or an access error is a separate case. A standard or ASR track is still only a candidate; check the file against the spoken content in several parts of the video. A handful of cues can be correct in a quiet video, so cue count alone cannot prove missing text.

`isCC` is a separate accessibility flag. It indicates whether a track contains closed captions for hearing-impaired audiences; it is not a substitute for `trackKind`, nor a completeness test. The [caption resource](https://developers.google.com/youtube/data/reference/rest/v3/captions) defines both. [Listing caption metadata](https://developers.google.com/youtube/data/reference/rest/v3/captions/list) is separate from [downloading the actual track](https://developers.google.com/youtube/data/reference/rest/v3/captions/download), which requires sufficient permissions.

When using a transcript export without track-role metadata, keep the role **unknown** and check coverage on the video itself. If you already have a timed export, use that; for supported YouTube material you have permission to process, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents optional SRT output. This TubeText-maintained guide does not claim its export identifies or filters forced tracks. No API call or Actor run was used for the example.
