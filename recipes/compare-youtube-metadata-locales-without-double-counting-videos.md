# Compare YouTube metadata across languages without counting the same video twice

A multilingual content researcher may collect the same video under several translated titles. Counting titles as video identities inflates the library; treating a returned title as proof of the spoken language creates a second error.

## Keep the evidence separate

1. Use the platform's video ID as the identity. Keep the URL, collection time and original observation separately.
2. In an authorized YouTube Data API response (`videos.list` with `part=snippet,localizations`), record the requested `hl`, `snippet.defaultLanguage`, default title/description, the returned localized text and relevant entries of `localizations`. The language request must be supported by the API. If a localization isn't available, the API can return the default metadata instead. Do not assume a requested French locale produced French text.
3. Keep audio, captions and metadata languages separate. `snippet.defaultAudioLanguage` describes the default audio track; it doesn't identify every playback track. The language of a transcript is evidence about that transcript, not the title's origin.
4. If the ID or localization evidence is missing, flag the record for review. Don't merge unrelated videos by identical title, or infer that text came from a human translator or an automatic translation system.

## Static example: three observations, one video

All identifiers and text below are invented. This is a logic example, not a live API result.

| Video identity | Requested metadata locale | Returned title | Evidence from the same API snapshot | Status |
|---|---|---|---|---|
| A | en | Repair a lamp | Default en | Default |
| A | es | Reparar una lámpara | Exact es entry | Localized |
| A | fr | Repair a lamp | Complete localization map has es only; default en | Default fallback |
| B | en | Repair a lamp | Default en | Separate video |
| A | de | Repair a lamp | Localization map not retrieved | Unknown |
| Missing | en | Repair a lamp | No stable identifier | Review, do not merge |

The first three rows represent **one video, not three**. Across A and B there are two identified videos, plus one unidentified observation that cannot safely be counted as a new or existing video. The German request remains unknown because its localization evidence is absent. The French fallback must not count as an available French translation. Even matching text across locales alone cannot establish fallback.

For a review or research table, preserve identifiers as strings and group accepted observations by exact video ID. Compare metadata within the same sufficiently fresh snapshot and query scope: a later title edit is a new observation of the same video, not a new video.

## Where TubeText fits

[TubeText YouTube Transcript & Subtitles API](https://apify.com/tubetext/youtube-transcript-fast) can supply video transcript material for this research when accessible and authorized. Its [published output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) documents optional `videoId`, `url`, `title`, `language` (transcript language), `source` (captions or AI) and transcript/timed outputs. Validate success status and required fields before joining. Its subtitle-language input does not select the title's localization; the public schema does not establish a complete localized-title map, default metadata language, or the origin of translated metadata. Join separately obtained authorized metadata using the exact ID. Existing delivered-video skipping is not a metadata revision detector.

This workflow does not change YouTube's viewer settings, prevent automatic translation or dubbing, or verify how every viewer sees the page. It neither requires nor assumes multiple paid transcript extractions per requested metadata locale. If you need another transcript language or version, decide that independently based on actual requirements and applicable Actor charges.

Official references: [video metadata fields](https://developers.google.com/youtube/data/reference/rest/v3/videos), [videos.list and hl](https://developers.google.com/youtube/data/reference/rest/v3/videos/list), [creator-localized titles and descriptions](https://support.google.com/youtube/answer/6289575). Use the official API and applicable terms; do not collect restricted or private content without permission.

Static illustration only; no live Actor, account, media or external API call was made for the example.
