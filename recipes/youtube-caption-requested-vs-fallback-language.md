# Don't label a fallback YouTube transcript with the requested language

A request for English can return an Arabic track if your app chooses a fallback. “English requested” only describes the input. If the app applies an English-only translation rule to Arabic text, it can skip translation or send it down the wrong path.

Keep separate fields for the requested tag, selected track ID and language, returned text language, and whether translation was requested and applied. YouTube's [caption resource](https://developers.google.com/youtube/data/reference/rest/v3/captions) identifies each track and its language. The [authorized download endpoint](https://developers.google.com/youtube/data/reference/rest/v3/captions/download) also has a separate translation option. These docs do not promise arbitrary public track downloads through the owner API.

| Observation in this static fixture | Correct record |
|---|---|
| Request English; choose a known Arabic track; no translation | requested: en; source: ar; returned: ar; show or explicitly translate Arabic |
| Request English translation of that Arabic track; verify translated output | requested: en; source: ar; returned: en; mark as translation |
| Extractor returns text without language metadata; no safe verification | returned: unknown; don't assume English or copy the request |

Preserve the original text before translating. If language identification is needed, record any detection as an inference and flag mixed or very short text for review. For [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast), map fields only after checking what your actual result exposes; this guide doesn't guarantee fallback metadata for every video. Example is synthetic, not an Actor run.
