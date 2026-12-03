# Decide whether a YouTube watch link means one video or a whole playlist

A copied watch link can identify a video and its playlist at once. If someone asks for one transcript, do not silently turn the playlist parameter into a batch. If they ask for the collection, keeping just the video ID would miss the other entries. [YouTube’s player documentation](https://developers.google.com/youtube/player_parameters) distinguishes loading one video from loading a playlist; its [playlist-items documentation](https://developers.google.com/youtube/data/reference/rest/v3/playlistItems/list) treats playlist inspection as a separate operation.

## Resolve the scope before running the export

For this fictional input, all IDs are placeholders:

`https://www.youtube.com/watch?v=AbCdEfGh123&list=PL_EXAMPLE_DEMO&index=4`

| Request | Clean input to pass along |
|---|---|
| “Transcribe this fourth video” | `https://www.youtube.com/watch?v=AbCdEfGh123` |
| “Show me what is in this playlist” | Inspect `https://www.youtube.com/playlist?list=PL_EXAMPLE_DEMO`; no transcript job yet |
| “Transcribe the first three approved videos from the playlist” | Confirm the selected entries, then submit their three individual video URLs |

Keep the original URL in your own log. The `index` in a copied link is useful context, but do not use it as a durable video identifier or permission to process neighboring entries. If the scope is unclear, preview the list and confirm what should run. Do not replace an unavailable selected video with the next one without telling the requester. See [how to map the transcript output back to the playlist](youtube-playlist-transcript-keyed-by-video-id.md).

The [TubeText YouTube Transcript input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents both individual-video and playlist inputs. For authorized public material, pass the clean input for the intended scope, verify any video cap, and check the AI fallback setting and applicable fees before running. The fixture checks URL parsing and scope only. It does not establish how any Actor interprets a mixed input, membership of a real playlist, or caption availability.
