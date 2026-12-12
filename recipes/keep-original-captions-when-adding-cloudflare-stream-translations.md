# Add a Cloudflare Stream translation without replacing the original captions

Generate the source-language track once, or keep the approved track you already have. For a translation, prepare a separate WebVTT file in the target language. Calling Generate again with another language isn't a translation workflow.

The [December 11 Cloudflare change](https://developers.cloudflare.com/changelog/post/2026-12-11-one-generated-caption-per-video/) limits each video to **one generated caption track**. A request to generate another language returns `409 Conflict`. The same change allows retrying a failed generation without deleting it first, superseding the older retry instruction in the [caption guide](https://developers.cloudflare.com/stream/edit-videos/adding-captions/).

| What you found | What to do |
| --- | --- |
| Source track ready and approved | Preserve it |
| Source generation in progress | Check status before doing anything else |
| Source generation failed | Confirm the video and language, then retry that generation without deleting the track |
| `409` when requesting another generated language | Inspect existing tracks; don't delete the source just to clear the error |
| Reviewed translation ready, target language absent | Prepare a separate WebVTT upload under the target language |
| Target language already exists | Reuse it if it's the approved version, otherwise stop for review before any replacement |

## Before the upload

1. Confirm the exact Stream video UID, cut and the approved translation locale. The file must match this cut's audio and duration. Check cue text and timing near the beginning, middle and end, especially after an edit.
2. Validate WebVTT format and the intended language tag. Check Cloudflare's documented 10 MB limit. Keep the original text and translation separate.
3. List the latest tracks. The language-specific upload endpoint can **create or replace** a track. A prior check for absence isn't an atomic guarantee. Coordinate writes for the same video and language, and stop if another workflow adds it before you write.
4. After an authorized upload, read back both languages and play them on the correct video. Test access as a permitted viewer; don't make a private or signed-only recording public to check captions.

**Fictional check:** Video A has an approved English track. A request to generate Spanish returns `409`. Keep English untouched. After checking that Spanish is absent, prepare a reviewed `es` WebVTT against video A's current cut. If Spanish appears while you're preparing it, compare versions before any upload.

If there's no source transcript and your organization permits external processing, [TubeText Any Video Podcast Transcript](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) can produce a draft SRT from supported media with `includeSrt` enabled. Review it and convert to valid WebVTT if needed. This is not a Cloudflare integration or a translation service, and this example has not generated, uploaded or replaced any tracks.
