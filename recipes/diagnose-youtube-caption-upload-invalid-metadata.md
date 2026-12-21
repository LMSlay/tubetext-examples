# Diagnose YouTube caption upload `400 invalidMetadata`

If an upload fails after you copied an existing track's metadata, don't regenerate the transcript first. YouTube's [caption resource reference](https://developers.google.com/youtube/data/reference/rest/v3/captions) documents response fields that are read-only in `captions.insert`. An error at request validation is different from an accepted track later failing to process.

| What you see | What to check |
|---|---|
| Insert returns `400 invalidMetadata` | Build a fresh request from the [insert reference](https://developers.google.com/youtube/v3/docs/captions/insert). Check the target video ID, language and track name. Don't copy the whole returned resource. Leave out read-only fields such as `status`, `failureReason`, `isAutoSynced` and `lastUpdated`. Preserve the timed file for this check. |
| A track exists and is `syncing` | Check that track's status later. Don't treat acceptance as proof the captions are ready, or upload another copy just because processing isn't finished. |
| The track exists and is `failed` | Inspect `failureReason`. An unrecognized format, unsupported format or processing failure is a different branch from invalid metadata. Verify the actual uploaded file format and file integrity before regenerating text. |
| Track status is `serving`, but viewers can't see it | Check `isDraft`, the target video's visibility, and the intended language in the actual player. A processed draft remains hidden from viewers. |

**Fictional example:** An authorized operator retains a timed English SRT from a prior version and copies metadata that says `status: "serving"`. Insert immediately rejects the copied request. Remove the read-only fields and check that the timestamps match the target edit before using the retained SRT. Even if processing succeeds, viewer visibility still needs a separate check.

For source extraction, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents optional SRT output. Source extraction and authorized channel upload are separate steps; this example doesn't upload captions, verify a live result, or grant write access to a channel.
