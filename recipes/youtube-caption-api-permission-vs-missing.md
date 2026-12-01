# YouTube caption download returns 403: permission or missing subtitles?

A video can show captions in the player and still return `403 forbidden` from the YouTube Data API. The player and the official download endpoint answer different questions.

## Check the failing step before retrying

| What you observed | What you can conclude | Next check |
| --- | --- | --- |
| `captions.list` returned a caption ID, but no subtitle text | The list response is track metadata, not the file. | On a video you can edit, download that specific caption ID. |
| `captions.download` returned `403 forbidden` | The request lacked permission to download the track. This is not evidence that the track is absent. | Check the authenticated account, its access to edit that video, and the documented OAuth scope. |
| `captions.download` returned `404 captionNotFound` | The requested track ID was not found. This does not establish that the video has no other tracks. | Re-list tracks for the exact video using authorized credentials. |
| `400 couldNotConvert` with a requested format or language | The requested conversion failed. | For an authorized control, omit `tfmt` and `tlang` to request the original; check the track status if the failure remains. |

Google documents 50 quota units for a list call and 200 for a download call, so one successful list plus one download is 250 units. These are API quota units, not dollars. See Google's [list](https://developers.google.com/youtube/data/reference/rest/v3/captions/list), [download](https://developers.google.com/youtube/data/reference/rest/v3/captions/download), and [error reference](https://developers.google.com/youtube/data/reference/rest/v3/errors).

## Use the workflow that matches the job

- **Your own upload, and you need the exact authored track:** use the authorized owner-side download or [Studio handoff](youtube-subtitle-editor-original-language.md). A new speech transcript is not a replacement for the original track.
- **Public video you are authorized to process, and you need a timed reading copy:** [TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast) is a separate workflow for accessible public captions, not a fix for YouTube OAuth. Start with one authorized video, set `aiFallback: false` to keep the check caption-only, select the desired language, and verify the returned language before accepting the result. The [input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents original-language fallback when preferences are unavailable. Check the [Pricing page](https://apify.com/tubetext/youtube-transcript-fast/pricing) before running.

Save the video ID, track ID (when available), language requested, language returned, and exact failure label separately. Do not convert permission failures into "no captions" or automatically authorize a paid speech-to-text retry. These are documented and illustrative troubleshooting paths, not the result of a live API or Actor run.
