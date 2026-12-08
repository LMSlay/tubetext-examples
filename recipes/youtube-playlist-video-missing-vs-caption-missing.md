# Separate a missing YouTube playlist video from missing captions

A transcript job can miss part of a playlist for different reasons. A playlist entry is not proof that the corresponding video was returned by a video lookup, and a video lookup is not a caption lookup. Keep the reason for an incomplete result instead of counting everything as “no captions.”

## Compare the two ID lists before reading transcripts

1. From the playlist response, keep its entry ID, position and `contentDetails.videoId` when present. The [playlist item resource](https://developers.google.com/youtube/v3/docs/playlistItems) makes the entry ID and referenced video ID separate fields. Follow pagination for the pages you intend to cover.
2. Compare the referenced video IDs with the IDs actually returned by [`videos.list`](https://developers.google.com/youtube/v3/docs/videos/list) in that same authorized context. Match on ID, not array order. If a successful lookup did not return an ID, record **video not returned**. If the lookup itself failed, record **lookup failed**. Neither is evidence about caption availability or definitive proof that a video was deleted.
3. For a returned video, check the transcript result separately. Evidence of a track does not prove download access: [YouTube’s caption download method](https://developers.google.com/youtube/v3/docs/captions/download) can return an authorization error. Record that error rather than calling it an empty transcript.

| Synthetic observation | Record |
| --- | --- |
| Playlist points to A; successful video lookup returns A; transcript has text | Transcript captured |
| Playlist points to B; successful lookup does not return B | Video not returned, caption status unknown |
| Playlist points to C; video and track are returned; caption download is denied | Caption access denied |
| Playlist points to D; video lookup request itself failed | Lookup failed, caption status unknown |

Preserve a status for each observed playlist entry, even when there is no text to index. If the same video appears twice, you can reuse one transcript for both entries while retaining both positions. Do not guess about entries omitted by the playlist response itself.

If you export a public playlist with [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast), this is a reconciliation checklist for the returned results and any lookup evidence you already have. The examples are synthetic, not a live test or a promise that inaccessible videos can be retrieved.
