# YouTube caption tracks: listed does not mean downloadable

If a public YouTube video returns an English caption track ID in the Data API, don't mark the transcript as ready. The list response is metadata. As of December 2026, Google documents that an API key can list servable, non-draft tracks on public videos. Downloading through the Data API is a separate operation that requires permission to edit that video's captions.

## Keep the two checks separate

| What you see | What to record | What not to infer |
| --- | --- | --- |
| Public list returns a track ID and language | Track listed; file not verified | You have permission to download or reuse the captions |
| List omits an unpublished draft | Not visible to this caller | The owner has never created captions |
| Listed track, then download returns a permission error | Track known; download not authorized | No transcript exists or a paid fallback is necessary |
| Authorized download returns caption bytes | Check format, language, and nonempty cues | The returned file is in a requested target language unless you verify it |

An unauthenticated list does not tell you about non-public tracks. An owner troubleshooting their own video can inspect its captions in Studio or use an already-authorized integration. Don't request broader access merely to turn a metadata check into a download. For someone else's video, use only workflows you are authorized to use and check reuse rights separately.

### Small dry-run fixture

Suppose the public list for a synthetic video contains an English track called `track-A`. Its download attempt fails for lack of permission. Store `track_listed=true`, `file_verified=false`, and a separate permission status. A second synthetic record where the owner gets an SRT and checks two valid cues may have `file_verified=true`. Your batch should count **one verified file, not two**. These are your workflow fields, not YouTube or TubeText response fields. No credentials, live calls, or Actor runs were used.

For a separate, authorized workflow that already wants transcripts of supported public YouTube URLs, see [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast). Its listing documents the transcript export options. This example does not claim that the Actor calls the official captions API, inherits an owner's permissions, or can retrieve a particular track.

Official references: [captions.list](https://developers.google.com/youtube/data/reference/rest/v3/captions/list), [captions.download](https://developers.google.com/youtube/data/reference/rest/v3/captions/download), [caption resource](https://developers.google.com/youtube/data/reference/rest/v3/captions).
