# YouTube captions are enabled but invisible: separate track, transcript and playback checks

A caption-style preview can work while the video overlay remains empty. That does not establish whether a particular video has a usable caption track. Conversely, successfully retrieving text does not establish that the YouTube player can display it.

## Start with the native player (no third-party run needed)

1. Record the exact video URL, selected caption language, device/browser, time and observed symptom. Use a public video that you are permitted to view.
2. On the same video, turn CC on if available, select the intended language, and reset caption appearance. Compare the actual playback, not just the appearance preview.
3. Look for **Show transcript** in the description. If it opens, check the text against a known point in the same video. Repeat with the same video and language in a clean supported browser, rather than comparing unrelated videos.
4. Record the result of each check separately: CC menu, transcript pane, and playback overlay. If the same symptom persists, report it to YouTube with reproducible details. Do not assume a service-wide outage from a single device or report.

Sources: [YouTube caption settings](https://support.google.com/youtube/answer/100078?hl=en), [native transcript instructions](https://support.google.com/youtube/answer/15930243?hl=en).

## Metadata is not caption text

For developers with authorization to use the applicable API and video, the official [captions.list](https://developers.google.com/youtube/data/reference/rest/v3/captions/list) endpoint exposes *metadata*, not the caption body. As documented on December 25, 2026, public video tracks listed using an API key are limited to playable, non-draft tracks. Authorized OAuth access is needed for private/unlisted videos or hidden/non-playable tracks. An omitted track does not prove it never existed. The separate [captions.download](https://developers.google.com/youtube/data/reference/rest/v3/captions/download) method requires permission to edit the video's captions. A public metadata result is not permission to download or reuse the content.

## Optional: checking transcript retrieval independently

The [TubeText YouTube Transcript API input](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents `aiFallback` (default on), `languages` (language preference) and `includeSrt` (optional SRT output). For a **native caption retrieval** diagnostic on permitted material, explicitly set `aiFallback: false`; do not accidentally compare a newly AI-generated transcript with the publisher's caption track. Request the intended language and validate the returned language rather than assuming the preference is guaranteed. The [output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) documents `status`, `source`, `language`, transcript data and error information. This is a separate text-extraction result, not a player-rendering test. Live Actor runs can incur result and Actor Start fees; AI fallback, if used, has its own billing. Consult the current [pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing).

### Fictional diagnostic records

| Native transcript | Overlay | Transcript service result | Supported interpretation |
| --- | --- | --- | --- |
| Visible | Missing | `ok`, `captions`, matching language | Text is available in these observed routes; overlay remains unresolved. |
| Visible | Visible | `ok`, `captions`, different language | Native playback works; retrieval language did not match the requested one. |
| Unknown | Missing | `ok`, `ai` | AI-generated text exists; native track availability remains unknown. |
| Not observed | Missing | `no_transcript` | No transcript returned in this attempt; not proof of permanent absence. |
| Unknown | Missing | `error` | Retrieval failed; do not classify the track as missing. |
| Visible | Visible | Unknown (not run) | Native route works; a third-party run is unnecessary for this check. |

The table is a static illustration, not captured API responses or a tested browser repair. An appearance preview alone proves none of these outcomes. For a separately authorized export, retain the original video identifier, actual language, source, status and capture time. Verify text alignment before reuse. TubeText supplies text data; it does not repair YouTube's overlay, prove the owner's caption publishing state, or promise access to restricted material.
