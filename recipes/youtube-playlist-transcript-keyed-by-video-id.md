# Map exported YouTube playlist transcripts by video ID

Use separate keys for the playlist entry and for the video. The [YouTube playlistItems resource](https://developers.google.com/youtube/v3/docs/playlistItems) has a playlist item ID and a separate `contentDetails.videoId`. Keep the playlist item and position when you need the ordered list; use the video ID to join an exported transcript. A title match can merge different uploads, and a single text value under each title can hide failures.

| Synthetic playlist-entry ID | Position | Video ID | Example transcript state |
| --- | ---: | --- | --- |
| item-1 | 0 | demoVideo01 | ok |
| item-2 | 1 | demoVideo02 | no_transcript |
| item-3 | 2 | demoVideo01 | Same video as item-1; retain both playlist entries |
| item-4 | 3 | demoVideo03 | No returned row; mark not_observed and investigate coverage |

1. Save a manifest for the intended playlist and observation time. Keep video ID, playlist item ID and position; separately log malformed inputs if there is no video ID. Do not make all missing IDs share an empty key.
2. Index the transcript export by video ID with language and capture time attached. Preserve the source status and any conflicting rows; when a row is absent, a cap, skip or failed discovery can look like a missing caption. Do not infer one from the other.
3. Left-join the manifest to the index and keep the manifest order. In this example the input contains four playlist entries and three distinct videos, with one successful transcript, one explicit no-transcript result and one unknown result. An unchanged transcript can be referenced by two playlist entries without copying or reprocessing it.

The [TubeText YouTube Transcript Scraper](https://apify.com/tubetext/youtube-transcript-fast) documents public playlist inputs and transcript rows with `videoId`, `status` and `channelName`. The table is a downstream data layout, not the Actor's output format, and requires a separate manifest if you need positions or coverage. For an authorized caption-only workflow, explicitly disable AI fallback and check the playlist cap and [current event pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing), including applicable Actor Start charges. TubeText Labs maintains the Actor. No playlist or Actor was run in this example.
